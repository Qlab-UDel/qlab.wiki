# SSH into sylvian through terminal
`ssh yourusername@sylvian.ling.udel.edu`

# Start a new remote desktop session in order to use the software installed on sylvian
* Download [x2go client software](https://wiki.x2go.org/doku.php/download:start)
* Start a new session or log into your existing session (if you are not connected to the network, you must VPN in)
* Session Name: sylvian
* Host: sylvian.ling.udel.edu
* Login: your username
* Leave everything at its default setting

# General rule of thumb for data organization
* NAS is mounted at /home/nas/.
* /home/nas/projects/blast/data is regularly backed up on NAS. Therefore, try not to save duplicate files in /home/nas/projects/blast/data.
* Every user in the qigroup (`groups`) has the read, write, and execution privilege in the folder of /home/qigroup.
* For files and folders you do not want other people to edit or read, save them in your own home directory: /home/yourusername/
