# Functions
Name|Decription|Arguments|Used registers|Note
----|----------|---------|--------------|----
tgbl_drawPicture|Draw picture|SI=picture address, DI=VRAM offset|AX, CX, DX, SI, DI|Can be called with a macro tgblm_drawPicture

# Macros
Name|Decription|Arguments|Used registers
----|----------|---------|--------------
tgblm_addPicture|Add picture|picture name, picture file (in quotes)|
tgblm_drawPicture|Draw picture|picture name, upper row, left column|AX, CX, DX, SI, DI