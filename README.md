Some examples to use `Abaqus/Explicit 2024` together with `Marmot`.

Call Abaqus with:

```bash
abaqus double=both mp_mode=threads
```

Currently, `Marmot` only works with `double` precision mode.
If you are using `Singularity/Apptainer`, the (default) MPI parallelization does not work.
Hence, we set the parallelization mode to `threads` (which is faster anyways).

As you will see, the `.fil` file export is quite buggy.
For instance, for the headed stud we need to correct one element set by hand.
For this, you need the newest version of the Abaqus-FilFileTranslator.
