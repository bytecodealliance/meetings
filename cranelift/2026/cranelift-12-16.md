# December 16 project call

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

- theotherjimmy
- vrtgs
- adamrk
- fitzgen
- cfallin

### Notes

- Updates
  - adamrk: no updates
  - theotherjimmy: just code reviews
  - vrtgs:
    - want to implement atomics better -- avoid `mfence` -- and also add
      support for other consistency levels (not just SeqCst)
      - split into several PRs: fix current lowering, add consistency
        immediate, add new lowerings
    - second pinned register?
      - (fast JIT tier using fastalloc -- regalloc is terrible)
      - probably better to do a good linear scan as a midpoint instead
    - new lowerings for pairwise additions
  - cfallin: no updates, just lots of review
  - fitzgen: lots of review
