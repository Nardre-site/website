# Introduction
In this write-up, we'll cover how to build a binary writer using [miasm](https://github.com/cea-sec/miasm). The idea behind this tool is to parse a PE32+ executable and inject a protection layer into it.

![[Pasted image 20261121191710.png]]

# Protection
The protection I added is called Control Flow Flattening. It works by flattening a program's control flow graph.

![[Pasted image 20261121191248.png]]

# Tool
In this section, we'll showcase what the tool can do.
## Patching
The tool takes an address where flattening should begin as an argument. It then overwrites the entry point with a `jmp` to our flattener and patches the original instructions with garbage bytes.
![[Binary Flattener-1796467510368.webp]]

## Sections
Two sections are created:
- `.flatten`: contains the entry point, the dispatcher, and the handlers.
- `.source`: contains data used by our flattener along with a jump table.
![[Binary Flattener-1796467985352.webp]]

## Entry_point and Dispatcher
The entry point initializes a few variables:
- `ind`: acts as our instruction pointer.
- `base_address` and `target_address`: used to compute the address of the next handler.
- `jump_table`: holds the offsets between the next handler and `base_address`.

The dispatcher simply computes the next handler.
![[Binary Flattener-1796468728937.webp]]

---

Here is a diagram of the dispatcher.
![[Binary Flattener-1797368928887.webp]]

## Handlers
There are two types of handlers:
- `breakflow`: instructions that break the control flow graph (`JMP`, `Jcc`, `CALL`, `RET`).
- `classic`: all other instructions.
### Classic
![[Binary Flattener-1796470234473.webp]]

### Breakflow
To simulate a `JMP`/`Jcc`, we use `MOV`/`CMOVcc` to update the instruction pointer when `cc` is true.
![[Binary Flattener-1796475890126.webp]]

---

To simulate a `call`/`ret`, we `push`/`pop` the instruction pointer.
![[Binary Flattener-1796476896818.webp]]
![[Binary Flattener-1796477041044.webp]]

---

To simulate a jump to the IAT, we pop the instruction pointer and push the dispatcher's address. When `GetStdHandle` returns, it jumps straight back to the dispatcher.
![[Binary Flattener-1796477139144.webp]]

![[Binary Flattener-1797369092322.webp]]

Here is the zoomed-out control flow graph, it's completely flattened.
![[Binary Flattener-1797368897104.svg|700]]

# Miasm
In this section, we'll cover a few Miasm features that can be used to build a binary writer.
By the end of the tutorial, you'll have a solid foundation for writing your own binary writer. You can find my flattener on GitHub: [Nardre/Binary-Flattener](https://github.com/Nardre/Binary-Flattener)

## VM

Let's start with a quick overview of the core objects we'll be working with:
- **Location database** (`loc_db`): maps symbolic locations/labels to concrete addresses and keeps track of their relationships during analysis and rewriting.
- **Import Address Table** (IAT): the PE structure holding function pointers resolved by the loader for imported APIs.
- **Assembly control flow graph** (AsmCFG): represents basic blocks and control flow edges between disassembled instructions.

---
### Location database
Miasm uses `LocKeys` to manage the offsets of different labels. Here, we can pick the offset of the entry point or the `jump_table`, for example.
There's also a special `LocKey`, `_`, which gets replaced with the address of the next instruction at assembly time.
```python
from miasm.core.locationdb import LocationDB    

loc_db = LocationDB()    
loc_flatten_entry = loc_db.get_or_create_name_location("flatten_entry")    
flatten_entry_address = 0x1444    
loc_db.set_location_offset(loc_flatten_entry, flatten_entry_address)    
print(loc_db) 
```

```python
# here is an exemple:
loc_key_0: 0x140016000 - base_jump  
loc_key_1: 0x140016008 - ind  
loc_key_2: 0x140016010 - address  
loc_key_3: 0x140016018 - jump_table  
loc_key_4: 0x140006000 - flatten_entry  
loc_key_5: 0x14000601b - get_pc_thunk  
loc_key_6: 0x140006026 - dispatcher  
loc_key_7: None - _  
loc_key_21: 0x140007000 - handler_0  
loc_key_22: 0x140007030 - handler_1  
loc_key_23: 0x140007060 - handler_2
```

---
### Import Address Table
The IAT holds the addresses of external functions.
```python
from miasm.analysis.binary import Container
from miasm.jitter.loader.pe import get_import_address_pe

with open(filename, "rb") as fdesc:  
    cont = Container.from_stream(fdesc, loc_db=loc_db)  
    pe = cont.executable  
    table = {}  
    for (dll, api), slots in get_import_address_pe(pe).items():    
        for slot in slots:  
            table[slot] = f"{dll}!{api}"    
    print(table)

```

```python
# Here is an exemple
DEBUG: Found 67 imports from IAT  
DEBUG: 0xa00360 -> gdi32.dll!CreateDIBitmap  
DEBUG: 0xa00368 -> gdi32.dll!DeleteObject  
DEBUG: 0xa003e8 -> kernel32.dll!VirtualProtect  
DEBUG: 0xa003f0 -> kernel32.dll!VirtualQuery  
DEBUG: 0xa00420 -> api-ms-win-crt-heap-l1-1-0.dll!free  
DEBUG: 0xa00428 -> api-ms-win-crt-heap-l1-1-0.dll!malloc  
DEBUG: 0xa004a8 -> api-ms-win-crt-runtime-l1-1-0.dll!_exit  
DEBUG: 0xa00530 -> api-ms-win-crt-string-l1-1-0.dll!strncmp  
DEBUG: 0xa00558 -> user32.dll!CreateWindowExW  
DEBUG: 0xa00568 -> user32.dll!DestroyWindow  
```

### Assembly Control Flow Graph
Miasm parses the executable and returns its control flow graph, which we'll modify afterward.
It contains:
- `AsmBlock`: the nodes of the graph.
- `AsmInst`: the instructions inside each node.
- `AsmConstraint`: the edges of the graph, notably `c_to` (jumps) and `c_next` (fallthroughs).

``` python
from miasm.analysis.binary import Container
from miasm.analysis.machine import Machine

with open(filename, "rb") as fdesc:
    cont = Container.from_stream(fdesc, loc_db=loc_db)
    machine = Machine(cont.arch)
    mdis = machine.dis_engine(cont.bin_stream, loc_db=loc_db)
    mdis.follow_call = True
    asmcfgs = {}
    address = cont.entry_point
    asmcfgs[address] = mdis.dis_multiblock(address)
    print(asmcfgs[address])
```

```python
# here is an exemple
DEBUG: Block: loc_key_0 (0x401420)  
DEBUG: Instruction : SUB RSP, 0X28  
DEBUG: Instruction : MOV RAX, @64[RIP (0x401424) + 0X2FF275] (0x7006a0)  
DEBUG: Instruction : MOV @32[RAX], 0X1  
DEBUG: Instruction : CALL loc_key_1 (0x401020)  
DEBUG:   -> loc_key_1 (0x401020)  
DEBUG:   -> loc_key_2 (0x401436)  
DEBUG:    
DEBUG: Block: loc_key_2 (0x401436)  
DEBUG: Instruction : NOP    
DEBUG: Instruction : NOP    
DEBUG: Instruction : ADD RSP, 0X28  
DEBUG: Instruction : RET    
DEBUG:    
DEBUG: Block: loc_key_3 (0x401060)  
DEBUG: Instruction : XOR EAX, EAX  
DEBUG: Instruction : CMPXCHG @64[RBX], RSI  
DEBUG: Instruction : JNZ loc_key_4 (0x401050)  
DEBUG:   -> loc_key_4 (0x401050)  
DEBUG:   -> loc_key_5 (0x401069)
```

---

## Flattenner
Let's see how to build our binary writer.

### Sections
We start by creating our two sections:
- `.flatten`: holds our instructions (`RX`).
- `.source`: holds our data (`RW`).

```python
from miasm.analysis.binary import Container         
with open(filename, "rb") as fdesc:         
   cont = Container.from_stream(fdesc, loc_db=loc_db)         
   pe = cont.executable         
   FLAGS_CODE = 0x60000020 # CNT_CODE | MEM_EXECUTE | MEM_READ         
   FLAGS_DATA = 0xC0000040 # CNT_INITIALIZED_DATA | MEM_READ | MEM_WRITE         
   flatten_size = 0x1444         
   source_size = 0x1444          
   flatten = pe.SHList.add_section(name=".flatten",         
                       data=b"\0" * flatten_size, flags=FLAGS_CODE)         
   source = pe.SHList.add_section(name=".source",         
                       data=b"\0" * source_size, flags=FLAGS_DATA)         
   print(flatten)         
   print(source)
```

### Data Labels
Next, we define the variables used by the flattener in `loc_db`.
```python
labels = [("base_jump", 0x1555), ("ind", 0x1666),
          ("address", 0x1777), ("jump_table", 0x1888)]
for name, address in labels:
    loc_key = loc_db.add_location(name)
    loc_db.set_location_offset(loc_key, address)
print(loc_db)
```

### Entry point / Dispatcher
In my flattener, the entry point and dispatcher are fixed, so we can use `parse_txt` to build an `AsmCFG` from text. However, `parse_txt` is very slow; we'll construct our blocks manually in the next section of the write-up.

Make sure all labels are properly defined; otherwise, RIP-relative instructions like `MOV QWORD PTR [RIP + ind - _]` won't resolve correctly.
```python
from miasm.core.parse_asm import parse_txt
flatten_entry_address = 0x14444
get_pc_thunk_address = 0x15555
dispatcher_address = 0x16666

entry_point_code = """flatten_entry:
                          MOV QWORD PTR [RIP + ind - _], 0
                          MOV QWORD PTR [RIP + address - _], 0
                          CALL get_pc_thunk
                          
                      get_pc_thunk:
                          POP R10
                          MOV QWORD PTR [RIP + base_jump - _], R10
                          JMP dispatcher
                          
                      dispatcher:
                          PUSH RAX
                          PUSH RCX
                          PUSH RSI
                          PUSHFQ
                          LEA RAX, QWORD PTR [RIP + jump_table - _]
                          MOV RCX, QWORD PTR [RIP + ind - _]
                          MOV RSI, QWORD PTR [RAX + RCX * 8]
                          MOV RAX, QWORD PTR [RIP + base_jump - _]
                          ADD RSI, RAX
                          MOV QWORD PTR [RIP + address - _], RSI
                          POPFQ
                          POP RSI
                          POP RCX
                          POP RAX
                          JMP QWORD PTR [RIP + address - _]"""

loc_flatten_entry = loc_db.get_or_create_name_location("flatten_entry")
loc_db.set_location_offset(loc_flatten_entry, flatten_entry_address)

loc_get_pc_thunk = loc_db.get_or_create_name_location("get_pc_thunk")
loc_db.set_location_offset(loc_get_pc_thunk, get_pc_thunk_address)

loc_dispatcher = loc_db.get_or_create_name_location("dispatcher")
loc_db.set_location_offset(loc_dispatcher, dispatcher_address)

asmcfg = parse_txt(machine.mn, 64, entry_point_code, loc_db)
list(asmcfg.blocks)[0].bto = {}
print(asmcfg)
```
### Handlers
For the flattening pass, I need to dispatch each instruction to a dedicated handler based on its category:
- **RIP-relative**: instructions using `RIP`-relative addressing.
- **Call**: `CALL` instructions.
- **Breakflow**: instructions that alter or terminate the control flow graph (e.g., `JMP`, `Jcc`, `RET`).
- **Classic**: all remaining standard instructions.
```python
  def contains_rip(instr):
     def aux(arg):
          if arg.is_id("RIP"):
              return True
          if arg.is_loc() or arg.is_int() or arg.is_id():
              return False
          elif arg.is_mem():
              return aux(arg.ptr)
          elif arg.is_op():
              return any([aux(_arg) for _arg in arg.args])
          else:
              print(f"{arg} {type(arg)} is unknown")
              return False
     return any([aux(arg) for arg in instr.args])
	 
  asmcfg = mdis.dis_multiblock(start_address)
  loc_key = loc_db.get_offset_location(start_address)
  block = asmcfg.loc_key_to_block(loc_key)
  for i, instr in enumerate(block.lines):
      print(f"{hex(instr.offset)}: {instr}")
      if contains_rip(instr):
          print("rip")
      elif instr.is_subcall():
          print("call")
      elif (instr.breakflow()):
          print("breakflow (ret, jmp)")
      else:
          print("classique")
```

```python
# output
0x401420: SUB        RSP, 0x28
classique
0x401424: MOV        RAX, QWORD PTR [RIP + 0x2FF275]
rip
0x40142b: MOV        DWORD PTR [RAX], 0x1
classique
0x401431: CALL       loc_key_2
call

```
#### Classic  AsmBlock
Let's build the `AsmBlock`s for our flattener, we'll focus only on the classic block case here.
Using memoization via `lru_cache` significantly speeds up constructing new blocks.
```python
import copy
from functools import lru_cache
from miasm.expression.expression import ExprInt
from miasm.core.asmblock import AsmBlock

@lru_cache()
def cached_fromstring(code):
    return machine.mn.fromstring(code, loc_db, 64)

def clone_instr(template):
    new_instr = copy.copy(template)
    new_instr.args = list(template.args)
    return new_instr

def create_mov_label_imm(label, value):
    template = cached_fromstring(f"MOV QWORD PTR [RIP + {label}], 0")
    imm_expr = ExprInt(value, 32)
    new_instr = clone_instr(template)
    new_instr.args[1] = imm_expr
    return new_instr
	
for i, instr in enumerate(block.lines):
    loc_key = loc_db.get_or_create_name_location(f"handler_{i}")
    loc_db.set_location_offset(loc_key, 0x14444 + i*0x30)
    orig = clone_instr(instr)
    mov  = create_mov_label_imm(f"ind - _", 0x1444)
    jmp  = cached_fromstring("JMP dispatcher")
    handler_block = AsmBlock(loc_db, loc_key)
    handler_block.lines = [orig, mov, jmp]
    print(handler_block)
```

```python
# output
handler_0  
SUB        RSP, 0x28  
MOV        QWORD PTR [RIP + loc_key_316 + -loc_key_317], 0x1444  
JMP        dispatcher  
```

### Patching
Once we have our `AsmBlocks`, all that's left is to patch our new executable.
```python
from miasm.core.asmblock import AsmCFG, asm_resolve_final         
from pwn import p64         
        
asmcfg = AsmCFG(loc_db)         
for block in handler_blocks:         
   asmcfg.add_block(block)         
        
patches = asm_resolve_final(machine.mn, asmcfg)         
for addr, raw in patches.items():                
   cont.executable.virt.set(addr, raw)         
        
jump_table_address = 0x403333         
cont.executable.virt.set(jump_table_address, p64(0x1444))         
        
open("out.exe", "wb").write(bytes(cont.executable))
```

---
# Conclusion
I also wrote a challenge using this tool for the French national computer science contest, Prologin 2027. You can try it out on [concours.prologin.org](https://concours.prologin.org/news/2026/12/05/edition-2027-capture-flags/) or on my [GitHub](https://github.com/Nardre/Binary-Flattener).
```
0835debdc243890df44c01c2b1fa8c46ed29bcf4b37d8670b9e28d1ad76fa55a  chall.exe
```
![[Binary Flattener-1798643977529.webp|477]]
![[Binary Flattener-1798644022488.webp|477]]

---
# Source
- [Software Tamper Resistance: Obstructing Static Analysis of Programs, Chenxi Wang, Jonathan Hill, John Knight, Jack Davidson Department of Computer Science](https://dl.acm.org/doi/10.5555/900898)
- [Tigress.wtf](https://tigress.wtf/flatten.html)

- [Image Source (themida)](https://www.oreans.com/Themida.php)
- [Image Source (Tigress)](https://tigress.wtf/flatten.html)
