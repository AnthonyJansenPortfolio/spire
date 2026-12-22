# Notes for Claude

Spire is an original, ad-free incremental tower defense game for phones.
Read `README.md` first (code layout, release steps, balance targets, phone
gotchas), then the top of `CHANGELOG.md`.

- The owner plays on an iPhone 16 Pro (402×874 points) from the home screen,
  upright and sideways.
  Design and test for that screen only, and mind the safe areas (Dynamic Island).
- Everything is in `index.html`. No build step, no dependencies.
- Every release bumps `VERSION` in `index.html` and `version.json` to the same
  number and adds a player-facing `CHANGELOG.md` entry.
- GitHub Pages serves `main` at https://anthonyjansenportfolio.github.io/spire/
  A change reaches the owner's phone only once it is on `main`.
- The address must not change: installed home-screen apps point at it, and each
  install keeps its own save.
- Never commit screenshots or scratch files.
- Until December 2026 this game lived in the `Portfolio` repo, under `spire/`.
- Test with `node tools/smoke.js`. Check balance with `node tools/sim.js`
  instead of guessing.
- The owner wants finished, tested updates released to `main` without being asked
  each time.
