[[FreeSurfer Overview]]

It's possible for things to go wrong while editing brains - here we have some common issues.

### Really Bad Surfaces

**If the white matter surfaces contain many big errors**, you may want to re-recon the brain from scratch - this will usually fix huge problems. If you decide to do this, do it **before** you make any CP/WM edits so you don't waste your time. To reprocess a brain from scratch, follow these steps:

1. **Delete all of the brain's current files, EXCEPT `mri/orig/001.mgz`.** Go to the subject's folder and *before you do anything make sure `mri/orig/001.mgz` exists*:
    ```bash
    $ cd /path/to/subjects/directory/subjectfoldername
    $ ls mri/orig
    ```
    This should display `001.mgz`. If it doesn't, you won't be able to reprocess the brain from scratch and *you shouldn't continue!!* If `001.mgz` is there, great! You can proceed. Now check to see what's in your subject's folder:
    ```bash
    $ ls
    ```
    This will display all of the sub-folders. Usually they are `bem`, `label`, `mri`, `scripts`, `src`, `stats`, `surf`, `tmp`, `touch`, and `trash`. Remove everything **except** `mri`:
    ```bash
    $ rm -rf bem label scripts src stats surf tmp touch trash
    ```
    Then go to the `mri` folder and delete all of the files. There's usually a folder called `transforms` here, delete that too:
    ```bash
    $ cd mri
    $ rm *.*
    $ rm -rf transforms
    ```
    Now everything should be gone except `mri/orig/001.mgz`. Just make sure it's still there:
    ```bash
    $ ls orig
    ```
    That should display `001.mgz`.
2. **Run recon-all on the brain.** This is similar to running CP and WM recon, except we tell FreeSurfer to recon from scratch with the `-autorecon-all` directive. SSH into ba3 and enter:
    ```bash
    $ export SUBJECTS_DIR=/path/to/subjects/directory
    $ echo "recon-all -autorecon-all -subjid <subject folder name>" | qsub -V -N <subject folder name> -o ./logs/ -e ./logs/ -q recon
    ```
    That will add it to the queue on ba3, and after ~24 hours it should be done, and you can review the brain.

### Reconstruction Troubleshooting

**If you notice that your job disappears from the iqstat queue after a few seconds** (you may also see that the **S** column says **E** or that your job color is green), there's been an error. Usually, this means that the queue believes that your job is still processing. In this case, you need to remove the file that makes the queue think this and reload the job onto the queue by doing the following:
```bash
$ rm /path/to/subjects/directory/subjectfoldername/scripts/IsRunning.lh+rh
```
*This removes the file.*

Now try reloading it on the queue with  
```bash
$ echo "recon-all -autorecon2-cp -autorecon3 -subjid <Subject Folder Name>" | qsub -V -N <Subject Folder Name> -o ./logs/ -e ./logs/ -q recon
```
for control point recon, or for white matter recon:
```bash
$ echo "recon-all -autorecon2-wm -autorecon3 -subjid <Subject Folder Name>" | qsub -V -N <Subject Folder Name> -o ./logs/ -e ./logs/ -q recon
```
[[FreeSurfer Overview]]