# hadrienl.github.io

The relay of Vibe Manager, now Polyvibe ([ADR 0046](https://github.com/hadrienl/polyvibe-dev/blob/main/docs/architecture/0046-polyvibe-rename.md)).

Once `hadrienl/vibe-manager` became `hadrienl/polyvibe-dev`, GitHub Pages stopped serving
`hadrienl.github.io/vibe-manager/`. This user site takes those paths over:

- `vibe-manager/appcast.xml`: the update feed every copy built before Polyvibe reads. It must list
  at least the first Polyvibe release, which then reads `https://polyvibe.dev/appcast.xml`. The
  release copies the feed here.
- `404.html` and `vibe-manager/index.html`: any other `/vibe-manager/…` address goes to the same
  path on `https://polyvibe.dev/`.
