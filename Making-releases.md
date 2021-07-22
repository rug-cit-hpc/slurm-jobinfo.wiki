In order to build new RPM packages, a new version of the `slurm-jobinfo` repository has to be released. This can be done by tagging the repository with a tag like `v1.2.3`, where the `v` is required! This will trigger a GitHub Action that makes a release on the [Releases page of the repository](https://github.com/rug-cit-hpc/slurm-jobinfo/releases).

The tag can be created and pushed as follows:

```
git checkout master
git pull
git tag -m "slurm-jobinfo release v1.2.3" v1.2.3
git push --follow-tags
```

