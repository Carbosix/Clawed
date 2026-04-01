**Quickstart**
Rust Build
Bash
cd rust
cargo build --release
Python Workspace
Bash
# View porting summary
python3 -m src.main summary

# Run verification tests
python3 -m unittest discover -s tests -v
Repository Layout
src/: Python implementation workspace.

rust/: High-performance CLI and runtime (API client, MCP orchestration).

tests/: Verification suite.

Porting Status
The project is currently a work-in-progress. It mirrors the architectural patterns, tool inventories, and subsystem structures of the original harness but is not yet a 1:1 functional replacement.

Disclaimer
This repository does not claim ownership of the original Claw Code source material.

This repository is not affiliated with, endorsed by, or maintained by the original authors.

This project is a clean-room rewrite intended for research into agentic workflows and tool-use architecture.
