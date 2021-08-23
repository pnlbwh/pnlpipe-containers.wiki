The recommended way to get our Singularity container is noted [here](https://github.com/pnlbwh/pnlpipe-containers#singularity). You may also build the container bootstrapping around our docker container:

```vim
export SINGULARITY_TMPDIR=$HOME
singularity build pnlpipe.sif docker://tbillah/pnlpipe:latest
```

But then you would have to source the software environment every time you use the container:

```vim
singularity shell pnlpipe.sif

singularity> source /home/pnlbwh/.bashrc
```