# root-repack

Repack ROOT files with configurable basket sorting, compression, and optional
event-count chunking.

## CLI

Run through pixi:

```bash
pixi run root-repack -o repacked input.root
```

Or execute the script directly from a pixi shell:

```bash
pixi shell
./main.py -o repacked input.root
```

Multiple inputs can be merged into one output:

```bash
pixi run root-repack -o merged input_*.root
```

Use `--n-events` to split or merge inputs into output chunks with at most that
many entries from the event tree. Consecutive input files smaller than the
threshold are merged into one output until the threshold is reached. The last
file contains the remaining entries when the total is not exactly divisible by
the threshold.

```bash
pixi run root-repack \
  --n-events 100000 \
  --event-tree Events \
  -o chunks \
  input_*.root
```

The `-o` option is always an output directory. Files are named `001.root`,
`002.root`, and so on inside that directory. If only one output file is needed,
the tool writes `001.root`.

Common examples:

```bash
pixi run root-repack --help
pixi run root-repack --dry-run --n-events 100000 -o chunks input.root
pixi run root-repack --force -c ZSTD=9 -s entry -o repacked input.root
pixi run root-repack --basket-size 64k -o repacked input.root
pixi run root-repack --basket-size Muon_*=128k -o repacked input.root
pixi run root-repack --auto-flush 100000 -o repacked input.root
pixi run root-repack --auto-flush 30M -o repacked input.root
pixi run root-repack --no-progress -o repacked input.root
```

Without `-o`, a single input file is repacked in place via a temporary file in
the input directory. In-place repacking is intentionally rejected for multiple
inputs and for `--n-events` mode.

## CLI Reference

### `input`

One or more input ROOT files. With one input and no `--output`, the file is
repacked in place. With multiple inputs, pass `--output`.

Use multiple inputs when you want ROOT objects and TTrees merged into one file,
or when `--n-events` should produce threshold-sized output chunks across file
boundaries.

### `-o`, `--output OUTPUT_DIR`

Output directory. The tool writes `001.root`, `002.root`, and so on inside this
directory. The directory is created if needed.

Without `--n-events`, one output file is written:

```bash
pixi run root-repack -o repacked input.root
pixi run root-repack -o merged input_*.root
```

These commands write `repacked/001.root` and `merged/001.root`.

With `--n-events`, the output directory can receive one or more files:

```bash
pixi run root-repack --n-events 100000 -o chunks input_*.root
```

If three output chunks are needed, this writes `chunks/001.root`,
`chunks/002.root`, and `chunks/003.root`.

### `-n`, `--n-events N_EVENTS`

Maximum number of entries from `--event-tree` per output file.

Use this when you want files of roughly uniform event counts for downstream
parallel processing, prefetching studies, or storage layout tests. Inputs
smaller than the threshold are merged into the same output until the threshold
is reached. Inputs larger than the threshold are split across multiple output
files. The final output contains the remainder.

```bash
pixi run root-repack --n-events 100000 -o chunks input_*.root
```

This mode requires `--output`; in-place repacking is rejected because a single
input can become multiple output files.

### `--event-tree EVENT_TREE`

Tree used to count events for `--n-events`. The default is `Events`.

Use this when the event tree has a different name or lives under a directory:

```bash
pixi run root-repack --n-events 50000 --event-tree mydir/MyTree -o chunks input.root
```

Only this tree controls chunk boundaries. Other objects and non-event trees are
copied or merged by ROOT according to their normal merge behavior.

### `-s`, `--sort {branch,entry,offset}`

Controls ROOT basket ordering in the output file. This affects physical I/O
layout, not event order or branch contents.

`branch` stores baskets for each branch contiguously. Use it for columnar
analysis that reads a small subset of branches, especially over remote storage
where fewer scattered byte ranges can help.

```bash
pixi run root-repack --sort branch -o branch_sorted input.root
```

`entry` stores baskets ordered by the first entry they contain. Use it for
sequential event loops or workflows that read many branches for each event
range.

```bash
pixi run root-repack --sort entry -o entry_sorted input.root
```

`offset` preserves the original physical basket order as closely as ROOT can.
Use it as a conservative baseline when benchmarking or when the input layout is
already known to be good.

```bash
pixi run root-repack --sort offset -o offset_sorted input.root
```

### `-c`, `--compress COMPRESS`

Compression setting for the output. The default is `same`, which uses the first
input file's compression settings.

Use `same` for conservative repacking:

```bash
pixi run root-repack --compress same -o repacked input.root
```

Use `ALGORITHM=LEVEL` to choose an explicit ROOT compression algorithm and
level:

```bash
pixi run root-repack --compress ZSTD=9 -o zstd input.root
pixi run root-repack --compress LZ4=4 -o lz4 input.root
pixi run root-repack --compress ZLIB=6 -o zlib input.root
```

Higher levels often reduce file size but cost more CPU. `LZ4` is typically a
good candidate for speed-focused tests. `ZSTD` is often a good candidate for
size/speed tradeoff tests. Benchmark with your real read pattern.

### `-k`, `--keep`

Ask ROOT to keep input compression unchanged for each input object during the
merge.

Use this when you want basket sorting or file merging without recompressing
data, or when inputs may have mixed compression and you want to preserve that
layout as much as ROOT allows.

```bash
pixi run root-repack --keep -o kept_compression input.root
```

Avoid combining this with an explicit `--compress` expectation unless you have
checked the output metadata. `--keep` tells ROOT to preserve compression, while
`--compress` configures the output file's compression setting.

### `-f`, `--fast`

Use ROOT's fast merge mode where possible. This favors copying raw basket bytes
instead of unstreaming and rewriting entries.

Use it when you only need merge/repack behavior that ROOT can perform as a fast
basket copy:

```bash
pixi run root-repack --fast -o fast input_*.root
```

Changing `--basket-size` or `--auto-flush` requires rewriting TTrees into
staging files first, because existing baskets cannot be resized in place. The
final merge may still use `--fast`, but the rewrite step is inherently slower
than a pure fast merge.

### `--basket-size BYTES|PATTERN=BYTES`

Rewrite TTrees with new branch basket sizes using ROOT's
`TTree.SetBasketSize`. A bare value applies to all branches. A
`PATTERN=BYTES` value applies to matching branch names. Repeat the option to
set multiple patterns.

```bash
pixi run root-repack --basket-size 64k -o repacked input.root
pixi run root-repack \
  --basket-size Muon_*=128k \
  --basket-size Jet_*=256k \
  -o repacked \
  input.root
```

Accepted suffixes are `k`, `M`, and `G`; unsuffixed values are bytes.

Use larger baskets when you want fewer baskets, less metadata overhead, and
larger contiguous reads. This can help sequential or remote reads, but can waste
I/O if downstream jobs read only a few entries from many branches.

Use smaller baskets when you need finer-grained access, for example random
small entry ranges. Too-small baskets increase metadata and read overhead.

ROOT may optimize basket buffers at the first AutoFlush. If you combine
`--basket-size` with a small positive `--auto-flush`, verify the stored basket
sizes with ROOT before drawing conclusions.

### `--auto-flush ENTRIES|BYTES`

Rewrite TTrees with a new `TTree.SetAutoFlush` value. This controls cluster
flushing: how often ROOT flushes all branch buffers so nearby entries are stored
near each other.

Positive unsuffixed values are interpreted as entry counts:

```bash
pixi run root-repack --auto-flush 100000 -o clustered input.root
```

Negative unsuffixed values use ROOT's byte-threshold convention:

```bash
pixi run root-repack --auto-flush -30000000 -o clustered input.root
```

Suffixed values are accepted as a convenience and passed to ROOT as negative
byte thresholds:

```bash
pixi run root-repack --auto-flush 30M -o clustered input.root
```

Use entry-count AutoFlush when you know the desired event cluster size, for
example to align clusters with downstream processing chunks. Use byte-count
AutoFlush when entry sizes vary significantly or when you want clusters around a
target byte size.

Avoid values that flush too often. ROOT documents that frequent flushing
increases I/O time, and small clusters can increase metadata and reduce read
efficiency.

### `-i`, `--iofeatures`, `--iof FEATURE`

Set ROOT I/O feature flags on the output. The available choices come from the
ROOT version in the pixi environment; currently the CLI exposes
`GenerateOffsetMap`.

```bash
pixi run root-repack --iofeatures GenerateOffsetMap -o with_offsets input.root
```

Use this only when you know a downstream reader or storage workflow benefits
from that ROOT I/O feature. Otherwise leave it unset.

### `-t`, `--temp`

Copy inputs to temporary files before processing.

```bash
pixi run root-repack --temp -o repacked input.root
```

Use this when the original input location is slow, remote-mounted, or unstable,
and local temporary storage is faster or safer for repeated reads. Avoid it for
very large inputs if local scratch space is limited, because it duplicates the
input data during processing.

### `--no-progress`

Disable tqdm progress bars.

```bash
pixi run root-repack --no-progress -o repacked input.root
```

Progress bars are enabled by default for normal CLI execution and disabled for
`--dry-run`. They track countable phases such as copying inputs, rewriting
trees for `--basket-size` or `--auto-flush`, staging split segments, and writing
output files. ROOT's internal `TFileMerger.PartialMerge` call does not expose
fine-grained progress, so a single large merge may still spend time inside one
step.

### `--force`

Overwrite existing output files.

```bash
pixi run root-repack --force -o repacked input.root
```

By default the tool refuses to overwrite existing outputs. Use `--force` for
reruns when you intentionally want to replace previous outputs. The tool still
refuses to write an output over an input path.

### `-d`, `--dry-run`

Validate inputs and print planned output paths without writing output files.

```bash
pixi run root-repack --dry-run --n-events 100000 -o chunks input.root
```

Use this before large jobs to confirm how many files will be produced and what
they will be called. In chunked mode, dry-run opens input files to count entries
in `--event-tree`.

### `-v`, `--verbose`

Increase ROOT merger verbosity. Repeat the flag for more output.

```bash
pixi run root-repack -v -o repacked input.root
pixi run root-repack -vv -o repacked input.root
```

Use this when diagnosing merge behavior or ROOT warnings. Leave it off for
batch production unless you need detailed logs.

### `-h`, `--help`

Print the CLI summary generated from the installed code:

```bash
pixi run root-repack --help
```

## Python API

```python
from root_repack import root_repack

outputs = root_repack(
    ["input_a.root", "input_b.root"],
    "chunks",
    n_events=100_000,
    event_tree="Events",
    basket_size="64k",
    auto_flush=100_000,
    sort="branch",
    compress="same",
    progress=True,
)
```

`root_repack()` returns the list of output `Path` objects. Existing output files
are not overwritten unless `overwrite=True` is passed. When `output` is set, it
is an output directory and files are named `001.root`, `002.root`, and so on.
The `repack(output, input, **kwargs)` wrapper is also available for the original
positional argument order.
