sphinxcontrib-drawio Release History
------------------------------------

Release 0.0.18 (Echandia fork)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- Pass ``--page-index`` to draw.io 1-based. draw.io counts pages from 1 since
  v27.0.2; the 0-based value exported the wrong page (``:page-index: 1``
  gave the first page) and is rejected by current draw.io (#106, #113).
  ``:page-index:`` and ``:page-name:`` stay 0-based. Requires draw.io 27.0.2
  or later.
- ``:page-name:`` and the out-of-range check count only ``<diagram>``
  elements.

Release 0.0.13
~~~~~~~~~~~~~~

- The extension now works by registering an ImageConverter post-tranform which
  aligns well with the provided functionality and helps solve a number of
  issues (#52, #55).
