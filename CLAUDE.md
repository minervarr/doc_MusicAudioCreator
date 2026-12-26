# SPLIT LAYOUT (2026-12-25)

This project was split into three independent sibling repositories. Old path in the monolith -> new place:

| Old path | New repo / path |
|---|---|
| CMakeLists.txt, LICENSE, ESSENCE.tex, include/, src/, instrumentos/*/(*.cc,*.hh) | src_MusicCreator (same path) |
| tools/nava/main.cc, CMakePresets.json | test_MusicCreator (same path; the CLI is a developer tool) |
| tests/, examples/, assets/lacrimosa_andre.musicxml | test_MusicCreator (same path) |
| instrumentos/*/oraculo.py, tools/ (oraculo_*, modulador/, medidas/, transcripcion/, armonia/, versiones.py, fragmento.py, probar_matrix.py, empaquetar.py) | test_MusicCreator (same path) |
| docs/, cronologia.*, discrepancias.csv, archivo_retirado/, assets/README.tex, reference/README.tex, CLAUDE.md, tools/cierre.py | doc_MusicCreator (same path) |

Build and run everything: `cmake -S test_MusicCreator -B build -G Ninja && ninja -C build && ctest --test-dir build`
(variables MAC_SRC_DIR / MAC_DOC_DIR). The rest of this file keeps the old paths (historical); scripts under tools/ and docs/
still assume the monolith layout (run them from a merged checkout) and were not adapted.

# CLAUDE.md

Project: **musicAudioCreator**, a from-scratch way to create electronic music
(precise timeline, DSD output, "infinite quality" audio, a LaTeX book that
reinvents notation, pure C++ standard library, Linux only for now).
Status (2026-12-16): the core (exact rationals, .nava parser, stereo renderer, WAV, `nava` tool,
C adapter) is built and tested; Mozart bars 1-8 are in
`examples/lacrimosa/v1-fiel.nava` (frozen; VERSIONS SYSTEM, author msg 29: never overwrite a version, add a new one with `tools/versiones.py nueva`; list in `examples/<piece>/versiones.lista`), generated from the verified MusicXML (author has not heard it yet); Matrix_Player decodes `.nava` locally. Next: the author listens. HANDOFF to a new chat (UPDATED 2026-12-17, msgs 84-85): read item 18 below, then `docs/01_handoff.tex`, last section "CIERRE DE LA SESION y como continuar" and its subsection "Texto de arranque" (paste-ready prompt). Phases 0-4 are done; open decisions belong to the author (--rejilla accept/reject, Dd kernel > 0, deferred list, listening). Nothing is committed. Msgs 86-88 (2026-12-17): audiophile review (`docs/01` "Revision de calidad audiofila" and the next section). DONE (msg 88): DSF last block filled with real loop output, integer-PCM gain from the CONTINUOUS peak, TPDF dither up to 20 bits (`--dither si|no`), `--rejilla` REMOVED (record in `archivo_retirado/rejilla.cc.txt`; ignore older mentions of it below). OPEN: band-edge jumps measured (`tools/medidas/saltos_de_banda.cc`), author asked about a smooth band edge; Msg 89 answered it: fidelity rules and Claude decides (band edge = whatever MEASURES closest to the ideal curve through a perfect low-pass; DSD/kernel > 0: harmonics until below declared precision). Author's method: first a faithful reference export regardless of time (certified rounding), then optimizations that give the SAME BITS one by one (SHA-256 equal) or fall back; msg 90: the faithful DSD reference comes FIRST; no draft mode (CD is just a faithful 16/44.1 export); ANY optimization that changes a bit is abhorrent and gets deleted (today: `--gpu-rapido`, GPU double-single, interpolated anchor tables, unless made identical). THE RELEASE GOAL is `docs/21_meta_lanzamiento.tex` (paste-ready `/goal` text, 9 conditions): read it first. **Msg 91: the /goal is ACTIVE. Phase 1 DONE in code (2026-12-17, `docs/22`): `nava exportar --dsd` uses ONLY the faithful reference `ReferenceDsd` (`src/reference.cc`; complete function in closed form `SynthTone::complete_dd`, Dd integral, certified rounding; uncertifiable values (exact 0 by symmetry) are declared, not fatal; independent oracle `tools/oraculo_referencia.py`, 111/111 at DSD64/128/256), resumable work file `base.dsdN.trabajo` keyed by own SHA-256 (`src/sha256.cc`), `--gpu-rapido` deleted, `--gpu`/`--banda` PCM only. It is SLOW (hours per piece). Next: faithful v1/v3 exports with hashes (v1 DSD64 started in `salidas/referencia/`), then phase 2 (faithful PCM), phase 3 (same-bit optimizations). LESSON: a declared error bound must include the phase uncertainty at wave jumps (amplified by fs/f); measured against the oracle before trusting it.** **Phase 2 DONE in code (2026-12-17, `docs/23`): `--pcm` uses ONLY the faithful `ReferencePcm` (complete function through a Kaiser-windowed sinc at fs/2, beta 30, +-20000 samples, chosen by MEASURING against brute force with `tools/medidas/borde_de_banda.cc`: old path was -99 dBFS off the ideal; Taylor moments in Dd times exact kernel coefficients; certified rounding to the grid; file starts N samples BEFORE time 0 (filter echoes kept); resumable work file per rate `base.pcm-RATE.trabajo`; f64 values at or below about -166 dBFS may be uncertified and are declared). GPU double-single, anchor tables, `--gpu`, `--banda`, `--nucleo-pcm` DELETED (record in `archivo_retirado/gpu_doble_simple/`). DSD queue `salidas/referencia/cola.sh` (v3 DSD64 then v1/v3 DSD128/256; hashes in `salidas/referencia/huellas.txt`; v1 DSD64 = ee40d52e...). Next: phase 3 (same-bit speedups), phase 4 (DFF, DXD preset).** **2026-12-18: phases 4 (DFF, --dxd, Matrix_Player probe `tools/probar_matrix.py`), 7 (CALIDAD/ESTIMADO before exporting) and 8 (`tools/empaquetar.py`, .tar.zst tested in bwrap) DONE; ninja check passes debug+release. Msg 92: PHASE 6 (playback) POSTPONED by the author, do not work on it now. Next: phase 3 when the DSD queue frees the CPU, then final faithful exports + hashes.** **2026-12-19 (msgs 101-102): the `.brava` file (`docs/24_brava.tex`, name chosen by the author): certified values before rounding, computed in parts on one or many computers and joined with the SAME bits (`nava brava [--parte K/N]`, `nava exportar --brava`, `--guardar-brava`, `nava info x.brava`; old `.trabajo` imported bit for bit; `src/brava.cc`, `tests/brava_test.cc`). Roadmap: B1 DONE; B2 (own correctly rounded math so any machine gives the same bytes; libm differs across glibc/CPUs), O (same-bit optimizations = phase 3), C (community) each presented to the author first.** **Msg 103 (2026-12-19, `/goal Terminar todas las etapas`): B2, O and C DONE (`docs/24` sections B2, O, C). B2: `nava::fm` (`src/fmath.cc`) correctly rounded with only IEEE basic ops; std::sin/exp/log/pow... FORBIDDEN in `src/` (guardian in `tests/fmath_test.cc`); certified values unchanged (6 real parts byte-identical); each .brava records `fm-1`. O: only same-operations-same-order changes (inline Dd with Dekker two_prod, per-interval constants in `src/reference.cc`, 4-lane PCM combine with per-lane select, PCM superblock 64 with parts still cut every 32 chunks): byte-identical (also v3 PCM), DSD 3.7-12.6x, PCM 1.5-1.9x; FFT convolution and precision on demand REJECTED (would change bytes of uncertified values). C: `nava coordinar` / `nava ayudar` / `nava verificar` (`src/comunidad.cc`, own POSIX sockets, port 7737), acceptance by C identical copies from different helpers + random spot check, coordinator execs the normal export at the end; `prestar.sh` in the package. Pending only with the author: the long v1 DSD64 check (ee40d52e), internet rendezvous, encryption.** **Msgs 105-109 (2026-12-19, `docs/25`): TWO PATHS AND A WALL. `nava renderizar --sin-precision` (marked preview: `.sin-precision` in the name, LIST/INFO mark inside, `nava info x.wav`; old name `render`) and `--con-precision` (= `nava exportar`); one is REQUIRED. Libraries `nava_preciso` (src/) and `nava_sin_precision` (`src/sin_precision/`: Sampler, render, `synthesis_rapida.cc`, nava_c); `nava_muro` (shared copy of the precise objects, `-Wl,--no-undefined`) STOPS THE BUILD if precise code calls preview code; guard `tests/muro_test.cc`. NEVER put preview code in src/ or call it from the precise path (author: "lo ultimo que yo quisiera"). The integer-PCM inter-sample peak now comes only from the certified samples (rigorous bound, deterministic). Msg 111: `nava auditar` DISCARDED (would cost as much as exporting; joining already checks SHA-256 per chunk; spot check exists). Next (author decides): careful review of the precise path + the author's own changes (commits c4909b1, ba717c6). Nothing committed.** **2026-12-20 (msgs 113-127, `/goal` of msg 125, `docs/26`): DIGITAL INSTRUMENTS, not simulated (author: perfect harmonics n f, any pitch, never menus of questions: prose only, also in ~/.claude/CLAUDE.md). `instrumentos/{organo,piano,viola}/` each with its own code (nothing shared, msg 115): data header, format reader, `preciso/` (double-double, inside nava_preciso and the wall) and `sin_precision/` (double, preview), and an independent oracle `oraculo.py` (Python decimal, partial sums, own quadrature). Seam: `src/instrumento.hh` (VozPrecisa: inicio, fin, exact corners, valor) walked by `src/reference.cc`; preview seam `src/sin_precision/instrumento_rapido.hh` used by `render()`. Infinite series in closed form with brightness rho; the piano's per-partial decay is linear in n so the series stays closed; pedals are piecewise-linear lines (damper integral exact, halo ODE exact; halo = pi^2/6 - 1 of an infinite piano); piano notes end at -400 dBFS (multiple of 1/1024 s, nava::fm). `tests/instrumentos_test.cc`: oracles 1e-29..1e-31, rate guardian identical in both paths, preview vs precise <1e-11. Versions v4-viola-organo, v5-piano (`tools/transcripcion/lacrimosa_instrumentos.py`). Msg 127: precise exports of whole pieces take hours: only SHORT excerpts in basic formats (`tools/fragmento.py`, `salidas/con-precision/`); the whole pieces wait for a night (author). Next: choir (vowels) and clean electric guitar are only sketched. v6-completa added (msg 131). Msgs 132-138: side LAB `laboratorio/` (git-ignored, one uv env per external tool: Demucs, dettato, Basic Pitch, MuScriptor large waiting for the author's HF login) transcribes and re-arranges Sad Eyes (`analizar.py`, `mozart_digital.py`, 135 bpm exact grid); only `tools/transcripcion/midi_a_nava.py` lives in the project; never ship lab content. Msg 144: the organ did not fit Sad Eyes; research and an instrument PROPOSAL (sinte, golpe, ruido, espacio, voz; author decides) in `docs/27_crystal_castles/`; lab version E (`crystal_sintes.py`) uses viola saws + sine bass. Msg 145: the author asked if an "ideal analog synth" fits the infinite master: simulated analog does NOT (drift, saturation, ODE filters), the IDEAL oscillator does: `instrumentos/sinte/` (`docs/28`; saw, pulse with moving width, square, sine; brightness = closed-form filter up to 0.98; unison 1/sqrt(N); sine sub; ADSR that never jumps; exact glide/vibrato; oracle 5.8e-30; resonance fits in closed form but is not built). Lab version F `crystal_sinte.py` (all synths = sinte, no organ; bands within 0.7 dB of the original; `medir_mezcla.py`). Voice instrument: later (msg 145). BEFORE CLOSING ANY SESSION remind the author: overnight full debug check + all precise exports (msg 143). Msg 149: the author DISCARDED Sad Eyes B-F and keeps A (organ); version G `organo_fiel.py` (`docs/29`): A's odd pitch was the bass `tapada:16` (its 1.5f fifth as loud as the note); bass `principal:8:0:0.47,flauta:16:-4:0`, synths `principal:8:0:0.45`, drums from the real drum stem with sinte (tonal hats), no voice; harmony 0.94. Open with the author: listen to G; trim docs/28's verdict table (msg 146).**

## GUIDING PRINCIPLE (indisputable; author's msgs 35-36) - above everything else

**This project makes a MASTER OF INFINITE QUALITY.** The music is a continuous function (the `.nava`);
every export (PCM, DXD, DSD) is only a *sample* of it, at the maximum real quality its format supports; the
ceiling is the format's, never the engine's. Nothing in the core may be limited to one format (no
fixed-rate-PCM tricks such as PolyBLEP by default). Release is blocked until: float32/float64 + DXD export,
native DSD export, and a robust path to the device. **DSD is native only: NEVER convert DXD (or any PCM) to DSD, in this project, ever (msg 37).** Compute is
Vulkan (CPU renderer = test oracle only); hardware limits are accepted but must be WARNED clearly in the program and in the
LaTeX manual (`docs/13`); target >= 1:1 render speed. Rules: `docs/11_principio_rector.tex`; PLAN and milestones (read
before writing code): `docs/12_plan_maestro.tex`. Author policies (msg 39, in `docs/11`): prefer MORE information than less (no band cut at 20 kHz); never eliminate data: peaks handled by a constant, declared, reversible gain (never clip/compress); live preview in 4 quality tiers (draft CPU / medium / high / real GPU), pause with a visible notice on underrun; no lavapipe. vk_compute and musicAudioCreator are AGPLv3 (msgs 39-40; LICENSE at root). DSD band/peak policy: author asked for a clearer explanation (msg 40), treat as PROPOSED not closed. The Vulkan compute engine is a SEPARATE reusable project, `../vk_compute`
(future git submodule; has its own CLAUDE.md and docs): audio kernels stay here, the generic engine lives there.

## Read first

1. `docs/00_original_message.tex`: the author's original message, verbatim (Spanish).
2. `docs/02_mensajes_del_autor.tex`: every later message, verbatim, in order.
3. `docs/01_handoff.tex`: requirements, decisions, open questions, process state.
4. `docs/03_pendientes.tex`: future wishes that must not distract from today.
5. `docs/04_diseno_primer_sonido.tex`: the approved design of the first step.
6. `docs/05_mapa_de_ruta.tex`: creative-but-realistic roadmap (ideas, milestones).
7. `docs/07_piedra_angular.tex`: THE cornerstone (2026-12-16): everything that happened and exists, read it right after this file.
8. `docs/08_linea_de_tiempo/`: the TIMELINE (author's msg 17). Data lives in `generar.py`; run `python3 -I generar.py` to regenerate `cronologia.tex/.csv`. Add every new event (and author message) there, with source and label.
9. `docs/06_plan_primer_paso.tex`: the implementation plan; tasks 1-9 done, task 10 (listening) is the author's.
10. `docs/09_lectura_andre.tex` + `assets/lacrimosa_andre.musicxml` (2026-12-16): the André score fully read into MusicXML and verified by pixel measurement (the digital original; read it instead of the PDF). One doubtful note left (tenor bar 6, in red). Corrections vs the old table are listed in the .tex.
11. `docs/11_principio_rector.tex` (THE guiding principle, release criteria, native DSD/Vulkan plan).
12. `docs/10_diseno_sintesis.tex` (2026-12-16): electronic synthesis, `.nava` format version 1 (`NAVA 1`: `onda`, `unison`, `sub`, `filtro`, `distorsion`, `lfo`, `curva`). Piece versions: v1-fiel (frozen), v2-electronica; WAVs via `python3 -I tools/versiones.py renderizar lacrimosa`.

12. `docs/15_discusion_formato_distribucion.tex` (2026-12-16): open discussion the author wants to take to Opus (is there a pure distribution format for the infinite-quality master? why 1-bit modulators push noise up; what to measure). Read it before touching DSD/modulator work.

13. `docs/16_plan_modulador_integral_exacta.tex` (2026-12-16, msgs 54-56): THE plan for native DSD from the exact function (exact-integral modulator, look-ahead, stages E0-E6 + R), theoretical DSD64-1024 comparison (`python3 -I tools/modulador/teoria_ntf.py`; all THEORETICAL; it is information for the export warning, NOT a project reference rate: msg 57 rejected my "DSD512 as reference"). Msgs 56-57: eradicate every per-sample computation (PolyBLEP, discrete filter, 4x+FIR distortion, per-sample noise); v2-electronica stays frozen, a NEW version (v3) uses the continuous blocks; show the author the concrete stage-R design before coding.

14. `docs/17_resultados_modulador.tex` (2026-12-16, msg 58): MEASURED results of stages E1-E4 of `docs/16` (code in `tools/modulador/`: `medir.py`, `modular.py`, `integral.py`, `busqueda.py`; raw output in `tools/modulador/resultados/`). Sections 6.1-6.7 are the post-review improvements (long stability runs, max|H| trade-off, H realized in DSD512/1024: use the sections cascade, idle tones). Stages R and E5 are NOT done: they need the author's approval first (present the concrete design before coding R). Msg 66 (provisional decision): DSD stays the main export, aimed at 0-20 kHz; NOT a final method nor aligned with the philosophy; open goal: find one that is (docs/17 sec. 10, docs/03).

15. `docs/18_ruta_continua.tex` (2026-12-17, msgs 69-70): audit of the code against the continuity rule and the ROUTE (A1, A2, E5, R4, R, E6). The sample-by-sample synthesis (`src/synth.cc`) was REMOVED (record copy in `archivo_retirado/`); `distorsion` and `onda=ruido` are rejected by the parser; synthesis tones are silent with a warning until redefined continuous; v2 is a frozen record the program no longer reads. Guardian test: two export rates give the same function. Open questions P1-P3 for the author.

16. `docs/19_registro_de_decisiones.tex` (msg 74): who decided what (author vs Claude, reversible). The author wants authorship: ALWAYS tell them what was decided and what comes next BEFORE starting a new phase; ask only non-obvious questions, deduce the obvious ones and report them.
17. **Phase 2 DONE (msg 80, `/goal`):** `nava exportar file.nava -o base [--dsd N]... [--pcm BITS@HZ]...` exports native DSD (any N x 44100 Hz, DSD128 default) and PCM (any integer width, f32/f64, any rate) with an info report; DSD loop in C++ (`src/dsd.cc`, bit-identical to `tools/modulador/modular.py`), exact-integral sampler (`src/sampler.cc`), WAV writer that NEVER clips (`src/wav.cc`), exporter with declared constant gain (`src/export.cc`). First Lacrimosa exports in `salidas/lacrimosa-v1-fiel/` (gitignored); measured in `docs/17` sec. 13. Use the release build for speed: `cmake --preset linux-release && ninja -C build/linux_release nava`. Next: phase 3, then 4 (`docs/18` RUTA DEFINITIVA).

18. **Phases 3 and 4 DONE (msgs 80-82):** continuous synthesis blocks (`docs/20`, `src/synthesis.cc`), v3-continua registered, precision ladder (`include/nava/precision.hh`: own double-double and arbitrary precision, validated 3e-32). GPU (msg 81: double-single): `shaders/synth_harm.comp`, `src/gpu_synth.cc`, `nava exportar --gpu`, validated 2.5e-13 vs CPU. **>= 1:1 MET in DSD64**: v3 DSD64 went 2204 s -> 29-34 s (0.73-0.85x the music, 3 runs, identical bits) with `--gpu`, 86 s CPU-only; DSD128 is 69.7 s (1.75x, NOT met, the export report warns). The real limits (measured, `docs/18`): the CPU (record/table preparation, ~540 ns per record), not the GPU; plus FALSE SHARING between the left/right modulators (fixed with `alignas(64)` inline state; lesson: a single-thread microbenchmark cannot see it, time inside the real pipeline). Pipeline: `Sampler::eval_begin/eval_end`, block b+2 is submitted while b+1 computes and b is modulated. `--gpu-rapido` (fp32 groups of 4, DSD64 only, -127..-139 dB) is opt-in and not recommended. **Double-double is connected to PCM wider than 53 bits** (`Sampler::eval_precise`, `WavWriter::write_precise`; classic tones at kernel 0; validated against a 256-bit oracle at 1e-32, `tests/pcm_precise_test.cc`); continuous synthesis is covered too since msg 83 (`SynthTone::value_dd`, `src/synthesis_dd.cc`; independent 90-digit oracle `tools/oraculo_sintesis.py` + `tests/synth_dd_test.cc` at 1.2e-29; whole v3 as 64-bit PCM in 77 s); only kernel > 0 still computes in 53 bits with a warning. DSD128 is a HARDWARE LIMIT of the chosen method (measured with nvidia-smi: GPU busy ~39 s of 67.8 s, i.e. ~the music length; CPU record prep ~52 s of work; moving prep to the GPU would ADD GPU work, so it is not the way). The way past it is a different method, option 3 of msg 81 (evaluate the kernel-integrated function on a grid of its own set by the export band and interpolate to each bit), which the author did NOT pick (asked, wanted to clarify): Claude added it as an OPT-IN, reversible `--rejilla` (default path untouched, bit-identical): DSD128 `--rejilla --gpu` 34.2-34.6 s for 39.8 s of music (0.86x, **1:1 MET**; 73.3 s default), same bits in two runs; function error vs exact per-bit 7.1e-9 (-160 dB of peak) over 40 windows (`NAVA_GRID_SCAN=1 build/linux_release/nava_grid_test`; `ninja check` runs a short one declaring 5e-8). LESSON: 5 windows said 3e-7, 40 said 4.6e-6 (-104 dB) until the STEPS of the harmonic count under the band (vibrato crossing the export band, `SynthTone::band_steps`) were made exact; never declare an error from a short sample. in-band noise of a DSD exported with `--rejilla` MEASURED = same as exact within 0.3 dB (DSD128 0-20 kHz -168..-181 dB; `tools/modulador/resultados/lacrimosa_dsd128_*.txt`); NOT measured: error over every bit, the listening; anchors 1/1024 s only inside that mode (changing the default path by 4e-9 for 10 % time was rejected). The author may reject it (row in `docs/19`; remove the option, nothing else changes). **SESSION CLOSED (msg 84): read the last section of `docs/01` ("CIERRE DE LA SESION y como continuar"); what remains (accept/reject `--rejilla`, Dd for kernel > 0, deferred list, the listening) belongs to the author, so the Stop goal hook will keep saying "unmet"; that is not unfinished phase work.** The author (msg 83) asked Claude to choose from what was already said: DSD128 limit ACCEPTED and warned (msg 37), double-double in continuous synthesis DONE (msgs 75-78). Next (author decides): kernel > 0 in double-double, the deferred list (continuous noise, DFF, live player, "pieza de metal", multiplatform). Gotchas: an `a*b+c` the driver may fuse breaks double-single (keep products unnormalised, see the shader comment); GPU timings on this laptop drift up to 30%, compare variants interleaved.

## Rules

- **REVIEW EVERYTHING BEFORE ANSWERING (author's msg 78, permanent).** Before answering or proposing, re-read what is already said on the topic: `docs/02` (grep the relevant messages), `docs/01` ("Ya respondido"), `docs/19`, `docs/11`, memory. The author is tired of repeating himself; never ask what he already answered, never ask for permission he already gave (msg 73 ordered phases 1-4 in order, continuously). Export scenario (settled): any PCM bit depth and rate, any DSD rate, native, no ceiling.
- **Terminology (author's msg 67, permanent):** never write "human"/"humano" for the listener; write *Homo sapiens sapiens*.

- **Automatic discard of finite-by-conception ideas (author's msg 69, permanent).** `distorsion` (all types), PolyBLEP, discrete filters, oversampling+FIR and per-sample noise are ERADICATED. Any block/effect whose DEFINITION uses a finite set of values, a step, a grid, a clip/limit or a bit depth is discarded at once, never proposed again; only continuous functions of time and amplitude are admitted (`docs/11`). Continuous = infinitely many values in a range; discrete = finite/separated. **Msg 75 (the deciding criterion): not mathematical continuity but "the master never limits what can be exported"; ask of every definition: does it allow export at ANY band, rate and precision, no ceiling? If it imposes one (e.g. noise only up to 96 kHz) it is useless and discarded. Saw/square are valid (infinite information). Only time may limit. Finite values are fine only in the exported file.**
- **EVERYTHING CONTINUOUS, NOTHING DISCRETE (author's msg 57, permanent; "GUARDA ESO").** Every block that makes or
  shapes sound is DEFINED as a continuous function of time: no sample grid anywhere in the definition (no PolyBLEP,
  discrete filters, oversampling+FIR, per-sample noise, random values at an internal rate). Discrete exists only in
  the exported file. Prefer exact closed forms; where none exists, solve the same continuous definition numerically
  with a declared tolerance on a grid of its own that never depends on the export rate. Exact rational times and
  pitches are not samples. Details: `docs/11` ("Regla de continuidad"), `docs/16` section 3.
- **No reference rate or format (msg 57).** The master is the function; whoever exports chooses; the audio engine
  plays the device's maximum. Rate tables are information for the export warning, never a project recommendation.

- **Audiophile quality, all inside the program (author's msg 34, permanent).** No normalization, limiting,
  compression or any dynamic-range reduction: overshooting full scale is allowed ("no me importa si
  sangra"); since msg 68 these are PROHIBITED, not even as options (only a constant, declared, reversible gain per piece, never above 0 dB). No external dependency, and avoid leaning on named
  third-party techniques (e.g. PolyBLEP): derive and write own. Audit status in `docs/10`.
- **Document every step by default (author's msg 31, permanent).** At the end of ANY step, without being
  asked: (1) save the author's message verbatim in `docs/02`; (2) add the events (with source) to
  `docs/08_linea_de_tiempo/generar.py` and regenerate; (3) update whatever changed among
  `docs/01_handoff.tex` (traspaso), `07_piedra_angular`, `03_pendientes`, `05_mapa_de_ruta`, this file;
  (4) run `python3 -I tools/cierre.py` and fix every warning. **Never invent a time**: take it from
  `date -u +%Y-%m-%dT%H:%M:%SZ` or a file's timestamp; mark approximate ones as such.

- **Always reply in Spanish in this project.** This is a direct and permanent
  order from the author (2026-12-16); it is very important to them.
- **Save every new author message verbatim** at the end of
  `docs/02_mensajes_del_autor.tex`, so the original idea stays traceable. Put
  decisions in `docs/01_handoff.tex` and future wishes in `docs/03_pendientes.tex`.
- **Dates and times: ISO 8601, pure UTC with `Z`, no time-zone modifier, always and forever
  (author's msgs 19-20).** Format `YYYY-MM-DDThh:mm:ssZ`, e.g. `2026-12-16T04:34:13Z`; date only
  `YYYY-MM-DD`. Never `+00:00`, never a written "UTC" label, never Lima or any other zone. Applies to
  every doc, the timeline, handoff, commit messages and replies.
- **Never ask what is already answered.** The author is bored by repeated
  questions. Before asking, check `docs/01_handoff.tex` (section "Ya
  respondido"), the other docs and the author's projects.
- The source file type is **`.nava`**, the author's own format (decided).
- **Do not write a new audio engine, and do not include one here** (no
  submodule, no copy): this project plays nothing. Matrix_Player is the player
  and the only app that carries `audio_engine`
  (`../Matrix_Player/framework/audio_engine`, a shared git submodule). Edit the
  engine at its source to add a `.nava` decoder backend through its
  `ae::Decoder` seam. Do not push or touch the shared repo remote without asking.
- `.nava` is a **universal format, like SVG**: a few general pieces that
  combine, never a catalog of one-off sounds. What matters most is that it
  translates into sound, not that the file gets created.
- **Stereo is native from the start** (left to right position per sound; more
  spatial cues like inter-ear delay later). Never mono-first.
- **DECIDED (author's messages 13-14): only Mozart's own bars 1-8 of the
  *Lacrimosa*, faithful (option A).** Source: `assets/` (Andre print, PDF pages
  55-56; the Vienna manuscript, pages 71-72, as a cross-check). No Sussmayr
  completion, no continuation of our own for now. The next bullet is the older
  idea, kept as history.
- First deliverable is real music, not a lone tone: the "weeping" passage near
  the middle of Mozart's *Lacrimosa* (Requiem K. 626), where it calms, returns
  stronger, weeps harder, then calms; transcribed faithfully, then reinterpreted.
  The author will judge by ear whether the emotion carries over. Get the notes
  from a public-domain score, never from memory as if faithful. Never call notes
  faithful unless the author has heard and checked them.
- **Design of the first step is APPROVED** (`docs/04_diseno_primer_sonido.tex`,
  draft 2). Next: `superpowers:writing-plans` (plan written as `.tex`), find the
  notes, create the structure and a git repo with `git_wrapper`, then the
  milestones in doc 04.
- Philosophy: **creative but realistic.** The book is where wild ideas live;
  the code lands them as something real and verifiable. The author is eager to
  start with code: first goal is one real sound, from `.nava` to the best
  output the device allows.
- **Indispensable requirement: infinite audio quality.** All audio the author
  creates or edits must be resolution-independent (a function that can yield as
  many points as wanted). Design everything with this in mind.
- Linux only for now. The author wants multiplatform (Windows, Android) later:
  keep that intent in mind but do not work on it yet.
- Use `git_wrapper` instead of plain `git` (`git_wrapper commit "msg"`; it has
  no `init`, so the repo was made with `git init`). **The repo is local only,
  with no remote, by the author's order: never push or add a remote.** Commits
  carry no `Co-Authored-By` line (the wrapper strips them).
- Build: `cmake --preset linux-debug && ninja -C build/linux_debug check`.
- Write documentation as `.tex` files (rendering is not needed).
- Explain before doing anything big.
- Think of a non-technical end user: ship a `.zst` package that works, with no
  "run this with sudo" steps.
- Everything is the author's own work: no external libraries. The author's
  libraries in `../Matrix_Player` and `../pureFrameworkLibs` may be read for
  reference and modified. The book uses the author's `apa7x` class in
  `../latexApaSeveTemplate`.
- Use CMake with Ninja. After CMake changes run `clangd-ready ensure` (the
  author's tool, in `../clangdReady`, on the PATH) so clangd gives no false
  positives; `clangd-ready diagnose <file>` explains one.
- Product code may be written now, but only following the approved design
  (doc 04) and a written plan. Anything outside that design goes back to the
  author first.
