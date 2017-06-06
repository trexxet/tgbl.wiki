# Common module functions and macros

## Functions

### tgbl_initVGA
Set VGA 80x25 text mode  
Spoils AX

### tgbl_shutdown
Shutdown

## Macros

### tgblm_fillScreen
Fill screen with char 
Args: char, color  
Spoils: AX, DI

### tgblm_clearScreen
Clear screen  
Spoils: AX, DI

### tgblm_fillScreenArea
Fill screen area with char  
Args: char, color, upper row, left column, height, width  
Spoils: AX, CX, DX, DI

### tgblm_clearScreenArea
Clear screen area  
Args: upper row, left column, height, width  
Spoils: AX, CX, DX, DI

### tgblm_hideCursor
Hide cursor  
Spoils: AH, CH

### tgblm_softReboot
Soft reboot