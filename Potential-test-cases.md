## Explicit key in flow sequence

libyaml had problems with it
```
[?]
```
```
[?]]
```
```
% echo '[?]' | docker run -i --rm yamlio/alpine-runtime-perl /yaml/bin/perl-refparser-event
Parser finished before end of input at /perl5/lib/perl5/YAML/Parser.pm line 4056, <> line 1.

% echo '[?]' | docker run -i --rm yamlio/alpine-runtime-static /yaml/bin/c-libfyaml-event
+STR
+DOC
+SEQ []
=VAL :?
-SEQ
-DOC
-STR
```

## Various flow sequences with empty keys/values

```
% echo '---
[c:]
---
[:]
---
c:
---
:' | docker run -i --rm yamlio/alpine-runtime-perl /yaml/bin/perl-refparser-event
+STR
+DOC ---
+SEQ []
+MAP {}
=VAL :c
=VAL :
-MAP
-SEQ
-DOC
+DOC ---
+SEQ []
+MAP {}
=VAL :
=VAL :
-MAP
-SEQ
-DOC
+DOC ---
+MAP
=VAL :c
=VAL :
-MAP
-DOC
+DOC ---
+MAP
=VAL :
=VAL :
-MAP
-DOC
-STR
```