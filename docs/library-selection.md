# Library selection

Check this page before writing code that a TTS library may already cover. Each row says when to reach for the library and, where a standard replacement exists, what it replaces. For detail on one library, read its page under [Repositories](repositories/) or run `tts-ctx repo <name>`.

| Library | Purpose | Reach for it when | Instead of |
|---|---|---|---|
| `tts_html_utils` | Utilities for simplifying HTML generation. | Producing any HTML output | Hand-built HTML strings (f-strings) |
| `tts_data_utils` | Utilities for working with 2D data. | Tabular data that TTS code consumes or produces | Raw pandas DataFrames for TTS-facing data (use `TtsDataFrame`) |
| `tts_papertrail` | Teamtools Studio reporting tools. | Generating reports | *Owner to confirm* |
| `tts_dtat` | Data trending and analysis tool library. | Trending and analyzing telemetry | *Owner to confirm* |
| `tts_fresh` | Standardized static flight-rule checking for common types. | Checking flight rules on common types | *Owner to confirm* |
| `tts_seq` | Library and tooling for manipulating flight sequences in Python. | Reading or editing flight sequences | *Owner to confirm* |
| `tts_seqdict` | Core sequence data structures for the TTS workspace. | Representing sequence data | *Owner to confirm* |
| `tts_spice` | Spice utilities and common code for TTS. | SPICE kernel and geometry work | *Owner to confirm* |
| `tts_plan` | A bare-bones planning and scheduling tool for TTS. | Planning or scheduling work | *Owner to confirm* |
| `tts_tower` | Core implementation for Tower. | Building on Tower | *Owner to confirm* |
| `tts_dexter` | Core implementation of Dexter. | Building on Dexter | *Owner to confirm* |
| `tts_dante` | Derivation Assistant for Novel Telemetry Expression. | Deriving telemetry expressions | *Owner to confirm* |
| `tts_dictionary_interface` | Core code for developing Python AMPCS dictionary interfaces. | Building AMPCS dictionary interfaces | *Owner to confirm* |
| `tts_events` | Repeatable event discovery and statistic calculation. | Finding and summarizing repeatable events | *Owner to confirm* |
| `tts_telemetry_store` | Ingestion and query mechanics for raw spacecraft telemetry and EVR data. | Ingesting or querying raw telemetry | *Owner to confirm* |
| `tts_leo_utils` | Generic low-Earth-orbit geomagnetic field utilities. | IGRF field intensity and field-intensity contour maps | *Owner to confirm* |
| `tts_genai_utils` | Utilities for GenAI integration and processing. | Integrating with GenAI services | *Owner to confirm* |
| `tts_utilities` | Shared TTS utilities. | *Owner to confirm* (its package description is currently the starter-template text) | *Owner to confirm* |
| `tts_starter_template` | Starter repo for new TTS projects with common structure, configs, and package scaffolding. | Starting a new TTS project | Scaffolding a project by hand |

Rows marked *Owner to confirm* have a purpose taken from the library's package description. The owner should fill in when to reach for it and any replacement it provides.
