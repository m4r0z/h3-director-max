# h3-director-max - fork changes vs upstream V1.2 (v2.3.0)

Upstream: https://github.com/muse-collective-26/MiniMaxH3-Director-V1.2 (MIT - LICENSE and NOTICE preserved). Model remains under the MiniMax H3 Community License.

## Code changes (muse_minimax_director.py)
1. turbo_preset + turbo_lora_strength widgets (appended after candidate_4, so upstream-saved workflows still load).
   - "auto": ref2v_turbo_4step LoRA -> model socket, fl2v_turbo_8step -> model_fl2va socket, applied internally per generation. Fixes the upstream example's single-external-LoRA-slot problem where Reference mode could get the fl2v distill. Hybrid Continuation now gets the correct turbo on BOTH checkpoints simultaneously.
   - Filenames overridable: MUSE_TURBO_REF_LORA / MUSE_TURBO_FL_LORA env vars.
   - Warns when steps > 12 with turbo on. BasicGuider path is already CFG-free.
2. MUSE_SCRATCH_DIR env var: Seed Hunt latent-only scratch folders are created under it when set. Point it at a synced volume (rsync/rclone) and the scout machine's Stage-1 latents become loadable by Refine on the master pod - same absolute path required on both machines (mount or symlink).
3. Extra comfy.model_management.soft_empty_cache() at each chunk boundary - steadier VRAM on 12GB scout hardware.

## Packaging
- Renamed package, cleared PublisherId, removed upstream's registry publish workflow (won't collide with their Comfy Registry entry). Node CLASS names unchanged - upstream workflows and ours stay compatible.

## Bundled workflows (workflows/)
- max_drama_scout_4070ti.json - 0.2MP, turbo_preset auto, steps 4, randomize, Candidate 2 on, external LoRA slot zeroed.
- max_drama_master_cloud.json - 1.0MP, turbo_preset auto, steps 8, fixed seed, ref max, external LoRA slot zeroed.
- muse_minimax_h3_director_V1.2.json - upstream example, untouched, for reference.

## Untested-by-machine disclaimer
Patched against upstream source and syntax-verified only - I could not run ComfyUI in this environment. First run: load scout workflow, 1 chunk, 0.2MP, confirm turbo log line "[MaxH3Director] turbo LoRA applied" appears twice with Hybrid Continuation (once per checkpoint), once without. Two-stage sampling with turbo remains an untested combo - keep it off with turbo, or run base-20 for two-stage.
