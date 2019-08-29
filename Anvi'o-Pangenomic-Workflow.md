Steps:
     Reformat Fasta Files
     Generate Prokka Gene Calls
     Parse .gff files
     Generate contigs Database (with external gene calls and important functions)
     Create Genomes Storage Database
     Generate Pangenome Database
     Layer Additional Data in Pangenome
     Get the enriched Functions
     Fix function annotations
     Create a manual database with those occurrences
     import layers from the original Pangenome
     Display Pangenome
Additional:
     You can run this code directly on the command line or segment them into bash scripts to submit to SLURM.
     If running on HiperGator Make sure to load the modules, either Prokka, Anvio, or Python to run.
     If you are running anvio on docker will get you to teh docker environment
          docker run --rm -it -v `pwd`:`pwd` -w `pwd` -p 8080:8080 meren/anvio:latest

     When you want to CLOSE OUT OF DOCKER  first press ctrl+c to kill the anvio server that is listening on port 8080.
     THEN you can logout of the docker environment by pressing ctrl+d



Reformat Fasta Files:
     Make a script and run (or run from the command line)
     Make sure to load anvio

          for i in *.fa
          do
               anvi-script-reformat-fasta $i \
                                   -o r_$i \
                                   --min-len 0 \
                                   --simplify-names
          done

Generate Gene Calls with Prokka:
     Load Prokka and run in the same folder as all the 'renamed' fasta files

          for i in `ls *.fa | awk -F "/" '{print $1}' | sed "s/.fa//g"`
          do
               prokka --outdir pk_$i --prefix  $i $i.fa --cpus 20
          done

     Consolidate the folders starting with pk_
          mkdir prok_docs
          mv pk_* prok_docs
          cd prok_docs

     Extract .gff files to outer folder
          mkdir prokka_gff
          cp pk_*/*.gff prokka_gff/
          mv prokka_gff/*.* /(folder where the reformatted fasta files are)

     Make directory for the reformated files and seperate from the original Files
          mkdir reform_fa_gff
          mv r_*.fa reform_fa_gff
          mv r_*.gff reform_fa_gff
          mkdir original_fa
          mv *.fa original_fa

Parse gff files using gff_parser.py to get gene annotations and gene calls
     Run

          wget https://raw.githubusercontent.com/karkman/gff_parser/master/gff_parser.py -O gff_parser.py
          pip install gffutils
          pip install argparse

     *(Below Can be made into its own script)

          for i in `ls *.gff | awk -F "/" '{print $1}' | sed "s/.gff//g"`
          do
               python gff_parser.py “$i”.gff --gene-calls “$i”_gene_calls.txt --annotation “$i”_gene_annot.txt
          done

     Make sure that the _gene_calls.txt and _gene_annot.txt files are in the folder with the reformated Files

Generate Contigs Database
     I would run this run as a SLURM job just because of how long it takes.
     Make a script (MAG_db.sh) in the same folder as the reformated files, gene calls, and gene annotations.

     module load anvio
     for i in `ls *.fa | awk -F "/" '{print $1}' | sed "s/.fa//g"`
     do
          anvi-gen-contigs-database -f "$i".fa -o "$i".db --external-gene-calls "$i"_gene_calls.txt -n "$i"
          anvi-import-functions -c "$i".db -i "$i"_gene_annot.txt
          anvi-run-hmms -c "$i".db
     done

Generate Genome Database:
     Take a look at the external-genomes.txt in vi or vim to make sure that it is tab delimited
     Use the external-genomes.txt and Run
          anvi-gen-genomes-storage -e external-genomes.txt \
                         -o HaloEndo-GENOMES.db

Run pangenome Analysis:
     run
          anvi-pan-genome -g HaloEndo-GENOMES.db -n HaloEndo

Layer Additional Data:
     Take a look at layer-additional-data.txt in vi or vim to make sure that it is tab delimited

     anvi-import-misc-data layer-additional-data.txt \
               -p HaloEndo/HaloEndo-PAN.db \
               --target-data-table layers

Gen Enriched Functions:
          You can choose whichever category, in my experience for this dataset, the categories all produced the same results

          anvi-get-enriched-functions-per-pan-group -p HaloEndo/HaloEndo-PAN.db \
                                                    -g HaloEndo-GENOMES.db \
                                                    --category isolate_genus \ #You can choose whchever category
                                                    --annotation-source Prokka:Prodigal \
                                                    -o HaloEndo-PAN-enriched-functions-genus.txt \
                                                    --functional-occurrence-table-output HaloEndo-functions-occurrence-genus.txt

Clean up the functional occurence table:
     YOU HAVE TO MANUALY ADD TABS after ^[:alnum:], s/^, and /name. I made this a script and checked with vi before running
          sed "s/[^[:alnum:]  _]/_/g" HaloEndo-functions-occurrence-genus.txt | \
          tr -s \_ _ | \
          sed 's/^  /name     /' \
          > HaloEndo-functions-occurrence-fixed-a-little.txt

     Cut down on repeat names and merge some instances

          cut -f 1 HaloEndo-functions-occurrence-fixed-a-little.txt | sort | uniq -d
          wget https://gist.githubusercontent.com/ShaiberAlon/aff0b2493637a370c7d52e1a5aacecea/raw/7e2647fa391bd55617cd4d7685c0056600ec4eae/fix_functional_occurrence_table.py
          ./fix_functional_occurrence_table.py HaloEndo-functions-occurrence-fixed-a-little.txt HaloEndo-functions-occurrence-fixed.txt

Create Trees for the Interface:

          anvi-matrix-to-newick HaloEndo-functions-occurrence-fixed.txt \
                           -o HaloEndo-functions-tree.txt

          anvi-matrix-to-newick HaloEndo-functions-occurrence-fixed.txt \
                           -o HaloEndo-functions-layers-tree.txt \
                           --transpose

Create a dry-run of the Database:
          anvi-interactive -p HaloEndo-functions-manual-profile.db \
                      --tree HaloEndo-functions-tree.txt \
                      -d HaloEndo-functions-occurrence-fixed.txt \
                      --manual \
                      --dry-run

Import layers for the tree

               echo -e "item_name\tdata_type\tdata_value" > HaloEndo-functions-layers-order.txt
               echo -e "HaloEndo_functions_tree\tnewick\t`cat HaloEndo-functions-layers-tree.txt`" \
                                       >> HaloEndo-functions-layers-order.txt

               anvi-import-misc-data HaloEndo-functions-layers-order.txt \
                                -p HaloEndo-functions-manual-profile.db \
                                -t layer_orders \
                                --just-do-it

          Import Information from Previous PAN.db
               anvi-export-misc-data -p HaloEndo/HaloEndo-PAN.db \
                    -t layers \
                    -o HaloEndo-layer-additional-data.txt

          Add that data to the manual Database
                    anvi-import-misc-data HaloEndo-layer-additional-data.txt \
                      -p HaloEndo-functions-manual-profile.db \
                      -t layers


Create the Visual (HAVENT TRIED YET BUT THE FILES ARE IN ORDER)
CANNOT VIEW VISUAL ON HiperGator

     anvi-interactive -p HaloEndo-functions-manual-profile.db \
               -t HaloEndo-functions-tree.txt \
               -d HaloEndo-functions-occurrence-fixed.txt \
               --title "HaloEndo Pan - functional occurrence" \
               --manual
