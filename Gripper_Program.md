# Gripper Program

---

### CUP_Grip

#0 : Grasp

- Input -> DI : 10, Output -> RG2-0 Width 80 mm, 10 N, DO : 10

#1 : Release

- Input -> DI : 01, Output -> RG2-0 Width 100 mm, 10 N, DO : 01

-----------

### Grip

#0 : Grasp

- Input -> DI : 10 & RG2-0 Width >= 40 mm, Output -> RG2-0 Width 80 mm, 15 N, DO : 10

#1 : Release

- Input -> DI : 01 & RG2-0 Width <= 40 mm, Output -> RG2-0 Width 100 mm, 15 N, DO : 01

---

### Grip_All

#0 -> 00 : Release

* Input -> DI : 00, Output -> RG2-0 Width 10 mm, 10 N, DO : 00

#1 -> 01 : Cup Grasp

* Input -> DI : 01, Output -> RG2-0 Width 80 mm, 10 N, DO : 01

#2 -> 10 : Block Grasp

* Input -> DI : 10, Output -> RG2-0 Width 40 mm, 15 N, DO : 10

#3 -> 11 : Board Marker Grasp

* Input -> DI : 01, Output -> RG2-0 Width 25 mm, 20 N, DO : 11




