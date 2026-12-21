Match executables with a two-digit minor version, such as ``python3.11``, when searching ``PATH``.
Previously only ``python3.0`` to ``python3.9`` matched, so searching for 3.11 could return a ``pypy3`` that reports 3.11 instead.
