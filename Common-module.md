# Common module functions and macros

## Functions

Name|Decription|Arguments|Used registers
----|----------|---------|--------------
tgbl_initVGA|Set VGA 80x25 text mode||AX
tgbl_shutdown|Shutdown||

## Macros

Name|Decription|Arguments|Used registers
----|----------|---------|--------------
tgblm_fillScreen|Fill screen with char|char, color|AX, DI
tgblm_clearScreen|Clear screen||AX, DI
tgblm_fillScreenArea|Fill screen area with char|char, color, upper row, left column, height, width|AX, CX, DX, DI
tgblm_clearScreenArea|Clear screen area|upper row, left column, height, width|AX, CX, DX, DI
tgblm_hideCursor|Hide cursor||AH, CH
tgblm_softReboot|Soft reboot||