## Pointers

- Pointers do have downsides - leaks, dangle yes but ref static vars after they're Oo existense, access strcutures beyond bound

- Unitialised and NULL pointers differ. NULL means assigned NULLL. 
    - global and static pointers are assigned NULL
    - NULL points to the null conceecpt(def of null concept differes w implmeentaiton)

- some illegal pointer assignments. *p = &constant(&125), = expression(x + Y), = register var

- arithmetic on pointers works on data type, p+1 means diffrent for int*, char* etc
    - same with subtraction p2-p1 = 4 could mean diffrently for int and char pointers
Esentially, they do not work with raw bytes, the data type is implcit.
