from pandas.io.excel._openpyxl import OpenpyxlReader
if not hasattr(OpenpyxlReader, "_old"): OpenpyxlReader._old = OpenpyxlReader._convert_cell
OpenpyxlReader._convert_cell = lambda self, cell, *a: cell.value if cell.data_type == "e" else self._old(cell, *a)
