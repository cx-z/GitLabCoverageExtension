# GitLabCoverageExtension agent routing

This [CodeCoverageHub](https://github.com/cx-z/CodeCoverageHub) component renders server-verified iOS / LLVM and Android / JaCoCo line coverage in GitLab MR diffs. Collection and analysis belong to the SDKs and server; keep page/ref/line identity checks intact.

## Repository path ownership

- Read `README.md` and `docs/dom-validation.md` before relevant source files.
- Keep manifest/assets relative to this repository and use extension URLs for browser resources.
- Shell/Node tools must locate their repository from their own source file, never cwd or a platform parent directory name.
- Keep server origins configurable; URLs and GitLab repository-relative source paths are not local filesystem paths.
- Validate scripts from an unrelated cwd; do not include generated company builds or private data in Git.
