### If working from a computer that is not the Qi Group Computer:
1.	Open Terminal on your Mac
2.	ssh qigroup@mindhive.ling.udel.edu
3.	“Are you sure you want to continue connecting (yes/no)?”
4.	Enter password.
### Both computers:
5.	Run command:
```bash
python /Users/qigroup/Documents/project/blast/scripts/edit_freesurfer_surface.py
```
6.	When the software loads, ensure Project Surface Directory reads **/Users/qigroup/Documents/project/blast/[whereever the reconstructed file is]**
7.	Enter the subject ID.

These edits are listed in the general order in which they should be done; the process usually goes like this:  
Quality Control > Manual Inspection of Data > Skullstrip > Reconstruction > Control Point Edits > Reconstruction > White Matter Edits > Reconstruction

* [[Qoala-T Quality Control]]
* [[Manual Inspection of Data]]
* [[Skullstripping]]
* [[Control Point Edits]]
* [[White Matter Edits]]
* [Troubleshooting](FreeSurfer-Troubleshooting) (if necessary)

For more reference material, or if something is not listed here, see [the official FreeSurfer wiki](http://ftp.nmr.mgh.harvard.edu/fswiki/FreeSurferWiki).