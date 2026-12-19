# Структура
- PageIndicator `Boolean` (1 байт)
- Checksums `UInt32` (4 байта)
- Registries [[02_Registries|Registries]]
- Data Length `Int32` (4 байта)
- Data [[03_Data|Data]]
- 0 `Byte` (1 байт)

# Размер страницы
Страница переносится в поток при достижении `MinPageSize`, который указан в ADFWritingOptions (по умолчанию - `2 KiB`).
Размер проверяется после записи корневого объекта.

# PageIndicator
Если он равен `1 (True)`, то далее идёт страница.
Если он равен `0 (False)`, то это конец файла (отсюда и нулевой байт в конце файла)