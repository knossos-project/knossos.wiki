## Cheatsheet Rationale

The cheatsheet pages are `.html` files that are displayed in a `QTextBrowser`. The `QTextBrowser` supports a [subset of CSS](http://doc.qt.io/qt-5/richtext-html-subset.html) and clicking on anchors.

Discarded alternatives:

  * `QWebEngineView`: Can display the web documentation directly in KNOSSOS and supports the complete CSS set, but requires linking against `QWebEngineWidgets` and is not available in static builds.
  * `QLabel`: Supports the same CSS subset as `QTextBrowser`, but does not support hypertext navigation which might become useful.

Opening KNOSSOS widgets directly from the cheatsheet is realized by anchors. To prevent anchor label duplication in the code and html files, the labels are defined as macros in an `htmlmacros.h`. The html files contain an ordinary include-directive and use the macros. This works because they are explicitly preprocessed.