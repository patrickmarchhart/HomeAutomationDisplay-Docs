# 4. Designing pages

[← Overview](README.md) · [Deutsch](../de/04-seiten-gestalten.md)

The display has several **tabs** (pages); on the display you swipe between them. They are designed in the config
tool in the tab **Design page**.

![Main window with tabs and page editor](img/tool_main.png)

## Tabs

- The column **Tabs** lists all pages. **+** adds one, the bin deletes, **▲ / ▼** move. Tabs can also be reordered
  by drag & drop in the list.
- Double-click a tab to rename it; **Icon** chooses a symbol.
- **Template** rearranges the tiles of a page at the push of a button (e.g. 2 × 2 tiles). With **1 tile** one block
  fills the whole page and shows more controls – examples in the [block catalogue](13-blocks.md).

## Tiles

1. Drag a block from **Loxone blocks** (left) onto the page – or select it and **Add selection to page**.
2. **Move:** drag the tile by its area. **Resize:** drag the bottom right corner. Both snap to halves, thirds and
   quarters; hold **Shift** for pixel-exact.
3. The **✕** at the top right of a tile removes it from the page.
4. Dragging a tile onto another tab in the tab list moves it there.

## Screens (pages longer than the display)

A page can be longer than the display; on the display you then swipe up. The blue dashed line separates the
**screens**. Each screen has a label “Screen height n” at its top right:

- **+** inserts an empty screen there, the **bin** deletes it with its tiles.
- Dragging the grip **⠿** moves the whole screen with its tiles, **▲ / ▼** one place up/down.

## Preview, undo, transfer

- **Preview** (check box above the editor) shows the tiles as on the display.
- **Undo / redo:** the arrows above the editor or Ctrl+Z / Ctrl+Y.
- **Transfer to display** sends everything to the display. The dot in the button („•“) shows changes not
  transferred yet.

Tip: settings changed on the display itself (e.g. favorites of the lighting controller) – fetch them first with
**Load from display**, otherwise the transfer overwrites them.
