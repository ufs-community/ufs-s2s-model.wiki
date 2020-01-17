
Because the MOM6 component in ufs-s2s-model consists of multiple submodules, creating a branch for development work can be tricky. Experience has shown that is usually best to first create the MOM6-interface branch separately and then update the ufs-s2s-model fork to use it rather than trying to create the MOM6-interface branch directly in the ufs-s2s-model fork. 

The following steps will show how Jane can create a branch of the MOM6-interface which will use a feature branch of her MOM6 fork. Jane can then create a ufs-s2s-model branch which uses this MOM6 feature branch contained in her MOM6-interface fork.

## Creating a MOM6-interface branch

1. Jane first makes sure her fork of MOM6-interface is up-to-date with the NOAA-EMC repository. Then she checks out her MOM6-interface into a _WORK_ area and creates a branch which will contain her update to the MOM6 repo.
```
git clone git@github.com:JaneSmith/MOM6-interface.git WORK
git submodule update --init --recursive
git checkout -b feature/mom6_interface_with_updatedMOM6
```

2. Jane then adds her branch of her MOM6 repository, fetches it, and points to her update branch.
```
cd src/MOM6
git remote add JD git@github.com:JaneSmith/MOM6.git
git fetch JD
git checkout feature/updatedMOM6
```

3. Jane now needs to return to the top of _WORK_ directory, sync the submodules for the new MOM6 branch within the MOM6-interface and edit the .gitmodules to point to her fork of MOM6:
```
cd ../../
git submodule sync
```
```
[submodule "src/MOM6"]
        path = src/MOM6
        url = https://github.com/JaneSmith/MOM6
[submodule "src/mkmf"]
        path = src/mkmf
        url = https://github.com/NOAA-EMC/mkmf
```

5. A git status will now show that both .gitmodules and src/MOM6 have changed. Committing the result should result in the feature/mom6_interface_with_updatedMOM6 branch in Jane's MOM6-interface fork. It will be pointing to her feature/updatedMOM6 branch in the MOM6 submodule.
```
git add src/MOM6
git add .gitmodules
git push --set-upstream origin feature/mom6_interface_with_updatedMOM6
```

## Updating ufs-s2s-model to use a new MOM6-interface branch

1. After cloning her fork of the ufs-s2s-model into a working area _WORK_, Jane creates a branch of ufs-s2s-model which will contain her branch for the MOM6-interface containing her MOM6 feature branch. 
```
git clone git@github.com:JaneSmith/ufs-s2s-model.git WORK
cd WORK
git submodule update --init --recursive
git checkout -b feature/s2s_with_updatedMOM6
```

2. Jane edits the .gitmodules to point to her MOM6-interface fork and then syncs the submodules:

```
[submodule "MOM6"]
        path = MOM6
        url = https://github.com/JaneSmith/MOM6-interface
```

```
git submodule sync
```

4. Changing into the MOM6 subdirectory and checking the remote should confirm that the MOM6-interface is using Jane's MOM6-interface fork:

```
cd MOM6
git remote -v
origin	https://github.com/JaneSmith/MOM6-interface (fetch)
origin	https://github.com/JaneSmith/MOM6-interface (push)
```

and _git fetch_ will bring in Jane's MOM6-interface branches and allow her to check out feature/mom6_interface_with_updatedMOM6 which contains her MOM6 fork with the feature/updated MOM6 branch:

```
git fetch
git checkout feature/mom6_interface_with_updatedMOM6
```

4. _git status_ at the top of _WORK_ will show that both .gitmodules and src/MOM6 have new commits. Jane can now add and commit her feature/s2s_with_updatedMOM6 to her ufs-s2s-fork

```
git add MOM6
git add .gitmodules
git commit
```

```
git push --set-upstream origin feature/s2s_with_updatedMOM6
```

Jane's ufs-s2s-model fork should now contain a branch feature/s2s_with_updatedMOM6 which points to her updated MOM6 branch in her MOM6-interface fork. 

Jane then double checks her work by doing a test checkout of her ufs-s2s repository to confirm that the MOM6 hash corresponds to the hash of her feature/updatedMOM6 branch in her MOM6 fork.
