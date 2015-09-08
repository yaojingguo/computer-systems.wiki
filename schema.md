## BCNF

Let R be a relation schema, F be the set of FDs given to hold over R, X be a subset of the attributes of R, and A an attribute of R. R is in BCNF if, for every FD X-->A in FD, one of the following statements is true:

1. A  ⊆ X; that is, it is trivial FD, or
1. X is a superkey.

| X | Y | A |
|---|---|---|
| x | y<sub>1</sub> | a |
| x | y<sub>2</sub> | ? |

## 3NF

Let R be a relation schema, F be the set of FDs given to hold over R, X be a subset of R, and A be an attribute of R. R is the 3NF if, for every FD X → A in F, one of the following statements is true:

1. A ⊆ X; that is, it is trivial FD, or
1. X is a superkey, or
1. A is part of some key for R.

Reserves(<u>sid: integer</u>, <u>bid: integer</u>, <u>day: date</u>, cardno: string)


- X is a proper subset of some key K. partial dependency.
- X is not a proper subset of any key. transitive dependency.

## ER

## MySQL inno_db

