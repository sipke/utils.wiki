### 'duplicate' patch to different repo and location
create patch file in original repo.

`git format-patch -1 <hash> --relative`

apply patch in new repo, with new 'location'

`git am -p<n> --directory <new-git-location> <patch>`

where 

n is number of directory levels to ignore on original .patch file.

new-git-location is the relative git path we want to patch to.