# Language choices — C, Rust, Blood (optional) (repeated pattern)

Status: current · Verified: 2027-01-02 against `main`
Stay in the product stack first. **Rust first** for new hot/native paths (parsers, tokenizers, crawlers, search, graph/vector loops, native CLIs/plugins). **C only** at platform/FFI boundaries (NDK/JNI, Unity ABI, tiny FFI hot paths), small and warning-clean. **Blood optional** for deterministic media/design/UI pieces via `anomalyco/blood` apps; pin the toolchain and keep it off production paths until proven. No new language without owner review; one owner and build path per language; no duplicate implementations.

Repo note: Unity C# stays the app; Rust first for offline Tamil model/dictionary plugins; C only via Unity native ABI where unavoidable; Blood optional for cinematic/design assets.
