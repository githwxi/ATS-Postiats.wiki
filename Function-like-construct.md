Source: `Google group discussion <https://groups.google.com/forum/#!topic/ats-lang-users/mMcihYwm9dw>`_

In ATS, we can use something like :code:`'(1, 2)` and :code:` dd`
$arrpsz is not a function. It is a function-like construct for constructing arrays.
In ATS, identifiers beginning with the $ symbol often represent constructs that
are function-like. For example, $list, $list_vt, $tuple, $tuple_vt, $raise, etc.

$arrpsz{T}(...) gives you a value of the type arrayptrsize(T, N), where N is the
number of arguments.

Code example for List0 int and list0 int
===============================================

.. code-block:: text

  val xs = ($list {int} (0, 2, 3)): List0 int
  val xs = (g0ofg1 xs): list0 int


Code example for arrpsz (int, 10) and array0 int
===============================================

.. code-block:: text

  val xs = $arrpsz{int} (2, 9, 8, 4, 5, 3, 1, 7, 6, 0): arrpsz(int, 10) (* end of [val] *)
  val xs = array0 (xs): array0 int


