# LMB 0.6.2 VRAM management in Tequila 0.4.3

Reference source is larp-more-better a712fff. The Tequila comparison starts at a32cc19 on vram-lmb-test. Select **VRAM Management → LMB 0.6.2** in the launcher and restart the game. Default uses Tequila. The switch is process-wide so a live allocator never changes rules underneath its allocations.

## Source comparison

| Area | LMB path and behavior |
| --- | --- |
| cardmem.rs | Keep DXGI's local budget and usage intact. Apply requested limits to the working budget. Subtract LMB's reserve for the target. Count heap growth and accepted copies since the sample, reuse texture blocks before asking for growth, and permit required fallback allocations. Copy placement uses LMB's frame generation allowance. |
| pager.rs | Lower the title pool with LMB's sizing rules. Lend during a pause against published room, limit increases to the original pool and the pause ceiling, and repay as usage falls. Notify after releasing the title lock, including a pause ending without a usable sample during free_map. Disable Tequila elastic changes and warm decommit policy. |
| mips.rs and keptagain.rs | Limit kept bytes using target, reusable heap space and LMB's floor. Protect recently requested evictions with a bounded pass each frame. Trim on release and submission. |
| texheap.rs, mips/maintenance.rs and D3D12MA | Use fixed blocks and LMB pool selection, fit and denser placement. Serialize normal and spill trimming. Maintain empty counts on block transitions under each allocator lock. On known cards below 10 GiB wake on submission 1 and every 24 thereafter. Start with three blocks free and at least 20% slack, continue with two blocks and 12.5%. Over target waive the percentage. Inspect up to 64 half-empty or emptier heaps. Stop before another move at 48 textures, 32 MiB or four refusals. Cool refused heaps for 120 submission ticks. |
| heaps.rs, sparse.rs, rt.rs | Separate small-card sparse and BLAS pools, size and limit pieces by pool, retain empty heaps by class and age, and retry growth after failure. Separate staging and compacted BLAS ranges. Bound oversized slab reuse and compact eligible prebuilt structures in batches. |
| host.rs, shadow.rs, residency.rs and slab paths | Use the card room signal for paging, LMB scratch and idle limits, mapped buffer eligibility and direct feed rules. Keep required resources and title demand outside discretionary trims. |
| pipeline | Retain graphics objects according to drawn history, blocking draws, explicit settings and quad variants. Guard retention at 4/6 GiB and 2/3 GiB commit headroom respectively. Idle hydration permits cached loads only, capped at 16 MiB per entry and 384 MiB total. Disable cold pipeline eviction. |
| Spill and diagnostics | Count consecutive looks above the actual system budget on the 7–17 GiB dedicated range. Request a trim after 12 looks with a 30-look cooldown. Consume on submission. Trim empty texture heaps, spare BLAS slabs, kept textures, idle card heaps and the small-buffer pool. Keep periodic counters without stepping Tequila's pressure, elastic or recovery controllers. |

## Compatibility differences and reasons

* Tequila owns adapter selection, launch settings and game hooks. The optional percentage cap uses LARP_CARD_BUDGET_PERCENT at startup because the LMB live settings callback is absent. Adapter simulation is excluded so the policy always sees the real hardware. Explicit renderer options and manual texture quality remain Tequila's.
* Tequila records texture operations across storage workers and command submissions. Its worker prepares placements and the submitting thread rechecks users, generations and pending changes before scheduling copies. A busy publication batch can defer a pass. A contended store can defer a trim until another submission or release. Blocking behind a storage worker here risks a queue lock cycle.
* The spill request is consumed at LMB's submission point. Driver releases run on Tequila's single trim thread because submission can hold queue locks. Completion can lag the triggering submission. Tequila retains fence retirement, growth serialization, alias validation and heap generation checks to protect outstanding references.
* Tequila owns BLAS rebuild and replay scheduling. Compaction runs at eligible prebuilt recording points and skips stale generations and replay conflicts. This can delay moves until the next safe recording point.
* Tequila's pipeline queue, cache format, manifest and shader compatibility checks are required by its renderer. Candidate availability and ordering therefore depend on Tequila's cache. Commit checks use Tequila's Windows available page file sample. The logs use Tequila's diagnostic schema so existing tooling continues to work.
* CPU-only caches, shader compilation scheduling, title-specific fixes and rendering features remain with Tequila. Workloads and reported usage can differ even under identical allocator rules.

## Hardware verification

Compare the same save, camera path and settings in both modes after separate launches. Exercise repeated map loads, pause/unpause, fast travel and RT rebuilds. On a sub-10 GiB card check texture relocation and empty heaps. On an eligible card compare sustained spill logs with the system budget and check cooldown. Verify periodic VRAM summaries during streaming and inspect for missing textures, stalls, device removal and synchronization errors. An automated build cannot establish hardware equivalence.
