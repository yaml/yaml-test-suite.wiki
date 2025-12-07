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
https://github.com/eemeli/yaml/issues/550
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

## Block scalars with explicit indentation & comments
https://github.com/eemeli/yaml/issues/547
```
% echo 'abc: |5 # no error
      # string 6
     # string 5
    #comment 4
   #comment 3

---

|5 # error at #comment 4
      # string 6
     # string 5
    #comment 4
   #comment 3' | docker run -i --rm yamlio/alpine-runtime-perl /yaml/bin/perl-refparser-event
+STR
+DOC
+MAP
=VAL :abc
=VAL | # string 6\n# string 5\n
-MAP
-DOC
+DOC ---
=VAL |  # string 6\n # string 5\n#comment 4\n
-DOC
-STR
```

## Various playground links

* https://play.yaml.com#ICAgIHwKICBmb28KICBiYXIK
* https://play.yaml.com#JVlBTUwgMS4xCiVZQU1MIDEuMQotLS0K
* https://play.yaml.com#JVRBRyAhIHRhZzpjbGFya2V2YW5zLmNvbSwyMDAyOgolWUFNTCAxLjEKLS0tCg==
* https://play.yaml.com#YQouLi4KYg==
* https://play.yaml.com#LS0tICF4ICF5Cg==
* https://play.yaml.com#LS0tLQ==
* https://play.yaml.com#IlwgCiI=
* https://play.yaml.com#KmZvbwo=
* https://play.yaml.com#eyZhbGlhcyAiZm9vIjoqYWxpYXN9
* https://play.yaml.com#JVlBTUwgMS4zIC4uLgotLS0K
* https://play.yaml.com#JVlBTUwJMS4xCi0tLQ==
* https://play.yaml.com#JVlBTUwgCi0tLQ==
* https://play.yaml.com#JVlBTUwgOTkuOTkKLS0t
* https://play.yaml.com#JVlBTUwgMS4yIHh5egotLS0=
* https://play.yaml.com#JUpTT04gMS4zIHh5egotLS0=
* https://play.yaml.com#LSAmfmAhQCMkJV4mKigpLV8rPVx8OzonIi4vPD4_Cg==
* https://play.yaml.com#LSAhQCMkJiooKS1fKz0nOzouLz8K
* https://play.yaml.com#LSAhfgo=
* https://play.yaml.com#LSB8CiB4CiAgIA==
* https://play.yaml.com#LSAiXHgwMSIK
* https://play.yaml.com#LSAiXF8gICAiCg==
* https://play.yaml.com#LSAiXF8iCi0gIlx4NWYiCi0gIl8iCg==
* https://play.yaml.com#LSAiXAkiCg==
* https://play.yaml.com#LSAiXHhhMCI=
* https://play.yaml.com#LSAiXF8iCi0gIlx4NWYiCi0gIl8iCg==
* https://play.yaml.com#LSAiXF8iCg==
* https://play.yaml.com#LSB8CiAgeAogICAg
* https://play.yaml.com#LSAiXAkiCg==
* https://play.yaml.com#LSAiXF8iCi0gIlx4NWYiCi0gIl8iCg==
* https://play.yaml.com#LSAiXCJcblxyXHRcL1wgXDBcYlxmXGFcdlxlXExcTlxQIgotICJceDAwXHgwN1x4MDhceDA5XHgwYVx4MGJceDBjXHgwZCIKLSAiXHgxYlx4MjBceDJmXHg1Y1x4NWZceDg1IgotICJcdTIwMjhcdTIwMjkiCg==
* https://play.yaml.com#LSAiXCJcblxyXHRcL1wgXDBcYlxmXGFcdlxlXExcTlxQIgotICJceDAwXHgwN1x4MDhceDA5XHgwYVx4MGJceDBjXHgwZCIKLSAiXHgxYlx4MjBceDJmXHg1Y1x4NWZceDg1IgotICJcdTIwMjhcdTIwMjkiCg==
* https://play.yaml.com#LSAiXGJcclxuXDBcZlwvIg==
* https://play.yaml.com#LSAiXGJcclxuXDBcZlwvIg==
* https://play.yaml.com#LSAnZicnYic=
* https://play.yaml.com#LSAhIGZvbwotICdmb28nCg==
* https://play.yaml.com#LSAiYVxueVx4MGF6Ig==
* https://play.yaml.com#CVtdCgkK
* https://play.yaml.com#CVtdCgk=
* https://play.yaml.com#LQkt
* https://play.yaml.com#CVtdCg==
* https://play.yaml.com#Zm9vOiAnYmFyICAgJyAgICAgCiAgICAgCg==
* https://play.yaml.com#ITx0YWc6eWFtbC5vcmcsMjAwMjpzdHI-IGZvbyA6CiAgITwhYmFyPiBiYXoK
* https://play.yaml.com#LSB4OiB8CiAgICAKICAgIHgK
* https://play.yaml.com#LSAiXHUwMDAwIg==
* https://play.yaml.com#IEM6IHsgIlwwIjogTlVMLCAiXGEiOiBCRUwsICJcYiI6IEJTLCAKICAgICAgIlxmIjogRkYsICJcbiI6IExGLCAiXHIiOiBDUiwKICAgICAgIlx0IjogVEFCLCAiXHYiOiBWVEFCIH0=
* https://play.yaml.com#Zm9vOiAiYmFyCiAJIAkgYmF6IAkgCSAiCg==
* https://play.yaml.com#Zm9vOiAiYmFyCgliYXoiCg==
* https://play.yaml.com#Zm9vOgogIGE6IDEKICAJYjogMg==

* https://play.yaml.com/#OiA6
* https://play.yaml.com/#eyA6a2V5OiB2YWx1ZSB9

## Various

ethiraric on matrix wrote their parser failed on this: 
```
[a: [b: c]]
```