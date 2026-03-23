# Sixel Graphics

> [!NOTE]
>
> This doc is a snapshot of <https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h3-Sixel-Graphics>.

If xterm is configured as VT240, VT241, VT330, VT340 or VT382 using the
`decTerminalID` or `decGraphicsID` resource, it supports Sixel Graphics
controls, a paletted bitmap graphics system using sets of six vertical
pixels as the basic element.

| Sequence                       | Description                                                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CSI Ps c`                     | Send Device Attributes (Primary DA), DEC graphics terminals, xterm. xterm responds to Send Device Attributes (Primary DA) with these additional codes: <br> `Ps = 4` ⇒ Sixel graphics.                                                                                                                                                                                                                        |
| `CSI ? Pm h`                   | Set Mode (with corresponding Reset Mode CSI ? Pm l ):<br>`Ps = 8 0` ⇒ Sixel Display Mode (DECSDM), VT330, VT340, VT382.<br>`Ps = 1 0 7 0` ⇒ use private color registers for each graphic, xterm.<br>`Ps = 8 4 5 2` ⇒ Sixel scrolling leaves cursor to right of graphic, RLogin, xterm.                                                                                                                        |
| `DCS Pa ; Pb ; Ph q Ps..Ps ST` | Send SIXEL image, DEC graphics terminals, VT330, VT340, VT382.<br>See: VT330/VT340 Programmer Reference Manual Volume 2: Graphics Programming Chapter 14 Graphics Programming<br>The sixel data device control string has three positional parameters, following the q with sixel data.<br>Pa ⇒ pixel aspect ratio<br>Pb ⇒ background color option<br>Ph ⇒ horizontal grid size (ignored).<br>Ps ⇒ sixel data |
