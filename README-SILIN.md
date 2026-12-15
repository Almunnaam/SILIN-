# SILIN website

Private storage of the SILIN website. The site is a single self-contained
`index.html` (7,265,753 bytes) split into 4 parts because the upload
connector rejects a single file of this size.

Reassemble exactly:

```sh
cat index.html.part1 index.html.part2 index.html.part3 index.html.part4 > index.html
```

SHA-256 of the reassembled index.html:
d92f50eb38a012942288ebf5040ddf0eed7aa5a9657b1fef852040d137e8e5af
