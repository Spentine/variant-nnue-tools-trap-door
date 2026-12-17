# Inspecting training data

The `validate_training_data` command has been removed from this build of variant-nnue-tools. Use `convert_plain` to make a temporary, human-readable view of a `.bin` file, and then load the binary file with the trainer's C++ data loader.

Start the engine with `stockfish.exe load variants.ini`, then send:

```text
setoption name UCI_Variant value trapdoor
convert_plain targetfile trapdoor-train.bin output_file_name inspect.txt
```

The output contains one `ply` field per training entry. Entries with `ply >= 24` were generated after the standard Trap Door board shrink. The packed training format does not preserve wall-square markers in the text FEN; the generator's variant rules and evaluation labels are applied before packing.

For a reproducible check that both separate datasets contain post-shrink entries, use `scripts/generate_trapdoor_data.py` in the sibling `variant-nnue-pytorch-trap-door` repository. It checks the converted record counts and removes its temporary text files.

If engine generation aborts, do not train on its partial `.bin` output. The helper refuses to overwrite existing files; use a fresh output directory or remove only the specific incomplete dataset before retrying.
