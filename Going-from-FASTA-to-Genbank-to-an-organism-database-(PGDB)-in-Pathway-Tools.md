## The Quick Way

The most simple method to create a new organism database (PGDB) in Pathway Tools is to download it from within Pathway Tools provided that it is already available on the biocyc website. Follow these steps:  
1. Open up Pathway Tools and click the _Tools_ menu and choose _Browse PGDB Registry_.  
2. A popup window will appear and in the search field you write the name of your organism, hit enter, and select the organism you want and click the _Fetch and Install Selected PGDBs_ button on the bottom of the window. You can select more than one database.  
3. Wait for it to download and install.  
4. Done!

##The Not So Quick Way
Or, if your organism isn't available in the biocyc database, and you don't have access to a genbank file of it, but you have access to the genome as a FASTA sequence, follow these steps:  
1. You need to create a genbank file, and there's more than one method to do that, I will give two examples. Either go to www.basys.com and submit your FASTA file for annotation and use the .gbk file from the results, or use PROKKA to annotate your sequence. BASys and PROKKA deserve their own tutorials but you're going to have to look that up on your own.  
2. Now that you have a genbank file you can open Pathway Tools and click on _Tools_ in the menu bar, and then click on _PathoLogic_, or you can alternatively press _ctrl + T_ to open up _PathoLogic_.  
3. This opens up a window with three choices in the menu bar. Click on _Database_ and _Create New_ to create a new PGDB.  
4. In the new window that opens up you need to fill in the required fields to give your organism or project an ID and so on. Finish by clicking _OK_ on the bottom of the page.  
5. A new popup window opens up asking you if you want to _Enter The Replicon Editor_ and that's what you want to do.  
6. In the _Replicon Editor_ is where you need to open up your genbank file that you either created with BASys/PROKKA/other tool or downloaded manually. Fill in all of the pertinent information.  
If you happen to have several contigs, you can click the _Add Contig_ button and add them there. Finish by clicking _OK_.  
7. This takes you back to the first _PathoLogic_ window where you can either click _Build_ and then _Trial Parse_ to see that it parses correctly, followed by clicking _Build_ and _Automated Build_, or you can skip that and click _Database_ and go straight to _Automated Build_ to create your new PGDB.  
8. This opens up a set of dialogue popups and your PGDB gets created. This can be time consuming and resource demanding. Make sure that your computer has at least 8 Gb of RAM for a normal bacterial genome of around 5 mbp, and at least twice that for genomes of 15 mbp and larger. This will ensure minimal usage of SWAP memory which is slow and can make the computer unresponsive.  
9. Once the PGDB has been successfully built, click _Database_ and _Save DB_ to save your new PGDB. You can now close the _PathoLogic_ window and your new PGDB database will be in the list of PGDBs in Pathway Tools.  
10. Done!