# December 02 project call

**See the [instructions](../README.md) for details on how to attend**

## Agenda
1. Opening, welcome and roll call
    1. Note: meeting notes linked in the invite.
    1. Please help add your name to the meeting notes.
    1. Please help take notes.
    1. Thanks!
1. Announcements
    1. _Submit a PR to add your announcement here_
1. Other agenda items
    1. _Submit a PR to add your item here_

## Notes

### Attendees

- adamrk
- theotherjimmy
- erikrose
- alexcrichton
- bjorn3
- uweigand
- vrtgs
- cfallin

### Notes

- vrtgs: tail call when same signature, no matter what
  - stack args require a little more care: might need copy of whole struct
  - copy all stack args into our own stack area
  - details of how it works, parallel-copy problem, ...
    - basically: reuse the existing tail-call implementation; modulo the
      callee's cleanup of stack area, its assumptions already hold for SysV and
      other ABIs too; so if stack area is the same size, all is well
  - s390x: tail calls not possible in all cases: same reg used for arg and
    also callee-saved; there is no possible value that satisfies both (original
    callee expects its original arg in register on return, but called func will
    preserve the new arg)
    - this is the fifth integer arg reg
    - cfallin: can we support if four or fewer int args?
      - yes
  - uweigand: why this and not the dedicated tail ABI we already have?
    - bjorn3: compatibility with LLVM
    - vrtgs: JIT tier-up with tails, LLVM for higher tier
    - cfallin: fundamental question is compat between two compilers (Cranelift,
      LLVM) with tail support ins ome ABI. We support tail in our own tail ABI,
      LLVM partially supports it in SysV ABI. Have to add to one compiler no
      matter what. So why not add Cranelift tail ABI in LLVM?
      - some discussion about GHC tail ABI, s390x efforts to put Wasmtime's
        tail ABI elsewhere, ...
    - general consensus: review this PR and take this approach for now for
      best-effort tail call support in all ABIs; Cranelift is allowed to say
      "not supported" for some signatures. Putting our tail ABI everywhere is a
      separate project.

- Updates
  - adamrk: no updates
  - theotherjimmy: no updates
  - erikrose: no updates
  - alexcrichton:
    - flag for erikrose: PR to change fuel/epoch checks to use preserve-all,
      saves cost
  - bjorn3:
    - working on adding TLS support to cranelift-jit
  - uweigand:
    - one PR today auto-closed?
    - discussion about the bot, AI policy, ...
    - if something with no human in the loop (from a "contribution bot") comes
      in, we don't want to reward this behavior
  - vrtgs
    - flags codegen is bad: recompute flags for each use
    - peephole pass to elide redundant recomputations of flags if nothing
      clobbered? happy to look at a patch if compile time impact is minimal
  - cfallin: no updates
