# General Overview
This pipeline was developed by Blake Stamps, utilizes the a primer set developed by Parada primer setset. al (2016) to amplify 16S/18S rRNA gene sequence, and is designed for Illumina MiSeq sequencingPE250 or PE300 sequencing. 

1. DNA extraction 
1. Initial 30 cycle Polymerase Chain Reaction (PCR) PCR (30 cycle) using 16S rRNA V4-V5 primers 515F_Y and 926R 
1. Clean-up with KAPA Pure beadsparamagnetic beads (0.8x) to get rid of primer-dimers.
1. Second, six cycle PCR PCR for barcode addition.
1. Second KAPA pure bead cleaning step.
1. Qubit quantification then put those numbers into the normalization spreadsheet.
1. Normalize by handSample Pooling and Normalization (2 people and 2 sets of pipettes makes the job much quicker).
1. Concentrate pool using 2 Amicon filters (and reloading). Final elution volume for ALL samples should be around 80 uL.
1. Send off for sequencing to GCB Duke Center for Genomic and Computational Biology 

# Detailed Protocol
_Tip: A general tip when using the multichannel is to use one's fingers to push the tips fully onto the pipette to ensure accurate pipetting.  _

## ### Primer Information
Archaeal, bacterial, and eukaryal 16S rRNA gene libraries amplified via PCR utilize primers that flank the V4-V5 region between the 515 and 926 base pair positions (E. coli reference). Primers 515F_Y and 926R were chosen for their ability to evenly amplify the V4 and V5 regions of all three domains, as described by Parada et al. (2016). The forward primer (M13-515_Y: 5’- GTA AAA CGA CGG CCA GTC CGT GYC AGC MGC CGC GGT AA-3’) contains the an M13 forward primer sequence (bold) ligated in addition to the 16S rRNA gene-specific sequence (underlined) to facilitate barcoding in a later PCR reaction (ref11). The utility of the reverse primer (926R: 5’-CCG YCA ATT YMT TTR AGT TT-3’) was illustrated by Parada et al. (2016).

## DNA Extraction

We uUse the one of the following kits for good yields from environmental samples: ZymoBiomics DNA/RNA (For co-extraction of DNA and RNA), DNA, or the Qiagen PowerLyzer kits for extracting environmental DNA samples.  For the most part following the protocols results in good yields.  However, depending on the sample type, optimization is necessary. 

_Tip 1: If dealing with low biomass systems, one can perform the final DNA eluting step into DNA LoBind Tubes._


1. Extract environmental sample using your desired kit. 
1. If dealing with soil samples, organics such as humics may interfere with PCR. Use the ZymoBiomics miniprep kit (D4300) that has an extra cleanup step.
1. Post-extraction, quantify sample using the QuBit broad range (BR) or high sensitivity (HS) assay – most biofilm or soil samples will use the BR assay, while low biomass (treated water, rock, etc.) should use the HS assay.
1. Record values into your lab notebook
1. Get a copy of the 16S sequencing excel notebook (16S_Sequencing.xlsx), and enter values into the “DNA_Conc.” Sheet. For each sequencing run, share this excel notebook and make sure everyone has recorded their data before proceeding.
1. Determine if a dilution is needed prior to PCR. Generally, we try to avoid using more than 10 ng DNA as input to 16S/18S PCR.   

_Tip 1: If dealing with low biomass systems, one can perform the final DNA eluting step into DNA LoBind Tubes._
_ Tip 2: If dealing with soil samples, organics such as humics may interfere with PCR. Use the ZymoBiomics miniprep kit (D4300) that has an extra cleanup step. _
_ Follow the Qubit instructions below to quantify the concentration of DNA in each sample and input the stock concentration values into the 16S_Sequencing excel workbook on the DNA_Conc. Sheet.  This can be used to determine if dilution is needed, and if so how much.  _



## PCR Polymerase Chain Reaction Amplification
When doing PCR amplification, one can put anywhere from 1-6 µL of template DNA into each PCR reaction.  It is desired to have 1 ng of template DNA total in each reaction i.e. 1 ng DNA/final reaction volume.  2 µL is usually a good rule of thumb, but with very high or low biomass samples other steps must be taken.  For very high DNA concentrations, it is recommended that one dilutes the samples before amplification.  Performing a 1:10 dilution usually is good enough.  The goal is to dilute the extracted DNA stock sample concentration to just under 20 ng/uL, then use the diluted solution as template for PCR amplification.  The dilution should be in another tube, do not dilute your stock extracted DNA sample directly.  The volume amounts below are for a reaction volume of 25 µL per sample.  

_Tip: A general tip whenWhen using the multichannel pipettor, ensure that all tips are firmly seated either by using is to use one'syour fingers to push the tips fully, or making sure you evenly seat the tips while in the box. This will onto the pipette to ensure accurate pipetting.  _


Start the UV timer on the PCR hood. 
Turn a thermocycler on, and select the program closest to “Parada 30 cycle” 
Check that the program is as follows: 
	 
1. If the program is wrong, change it back to the above temperatures and times. 
1. Press “run,” after a 5 minute preheat period the thermocycler will beep. Press “Unpause” to hold at that temperature.  
1. Open 16S_Sequencing.xlsx workbook and go to the PCR_Initial_Amplification sheet
1. Enter the samples names into the plate map in the desired orientation.  Make sure your orientation makes sense, because it will be like this for the rest of the run.
1. Don’t forget to include a PCR negative and positive control.  Including triplicate samples of a Mock culture as the positive controls is a good idea.  
1. Get the required amount of 5 Prime Hot MasterMix from the “PCR Mastermix” box located on the top shelf of freezer 4. 
	* Each tube contains 1 mL of MasterMix
	* Fill out the checkout sheet on the front of the freezer.  
	* Get aliquots of 20 µM of both the forward and reverse primers out of the freezers.  
	* The stock concentrations of the primers are 100 µM concentrations, do not use directly from the stock primer solutions. Please make aliquots and dilute them to the working concentration of 20 µM.  
1. Once the UV timer is done, take the required reagents and DNA solutions into the PCR hood.
1. In a sterile centrifuge tube or falcon tube (depending on your number of samples) add the specified volumes from the spreadsheet of Water + 5 Prime Hot + 515Y-M13 primer + 926R primer.  In that order.
1. Vortex to mix the solution.  
1. Aliquot 23 µL of the combined solution into each utilized well on the plate.
1. Tip: use the auto pipette
1. Pipette 2 µL of DNA into each corresponding well based on the designed plate map.  
1. Pipette up and down 10 times to facilitate mixing.
1. Cover the plate with the clear plastic covers. 
1. Use the Aluminum covers for storage and the clear covers for PCR.  The aluminum covers have caused problems in the past with evaporation and bad seals. 
1. Use the roller and press down firmly,  Use the white plastic blade to seal round the edge of the plate and between wells.  
1. Take the sealed plate to the thermocycler and press it down firmly into the metal holder. 
1. Closed the lid, and tighten heat plate by turning the wheel on top of the lid.
1. Tighten until firm resistance on the wheel is felt.
1. Press “Start” or “Unpause” based on the model of thermocycler to begin the process.
1. The run will take approximately 2.5 hours, and after finishing place the samples into the 4℃ fridge until bead cleanup #1.  

It is ok to store DNA samples at 4℃ for up to 2 weeks if the samples are to be used often.  Otherwise the samples should be stored at -20℃.

The idea is to mitigate the number of freeze/thaw cycles that the samples go through.  

Tip: This protocol can be performed as a 50 µL reactions, where each reagent volume and DNA template volume is doubled.  This results in more total amplicons later on in the process.  This is beneficial when dealing with samples that are not amplifying well in the PCR reactions, and trying to offset low DNA recovery after bead cleanup.

KAPA Bead Clean-up #1
Prior to barcoding samples must be cleaned. Primer-dimer, DNTPs, and primers remain in the samples, and if left, could cause issues in subsequent reactions. To do this there are multiple options, including column-based cleanup kits. We currently use paramagnetic beads that go under multiple names- AmpureXP (Beckman-Coulter) or Kapa PureBeads Protocol starts on page 4 of the KAPA Pure Beads Data Sheet.  The protocol below is for a 0.8X cleanup of a 45 µL amplicon solution.  The 45 µL is based upon using 5 µL from a 50 µL PCR reaction for gel electrophoresis, and then proceeding to the bead cleanup.  The above PCR reaction is designed to yield amplicons ~350 bp, and the 0.8X cleanup is designed to retain DNA fragments ≥300 bp.  This protocol can be performed on a well cleaned benchtop, and use of the multichannel and auto pipettes makes it easier/faster.

	Remove KAPA Pure Beads from 4℃ refrigerator, resuspend, and allow beads to equilibrate to room temperature. ~ 30 minutes.
	While waiting make 80% ethanol. 
	Add 36 µL of well mixed bead solution to the 45 µL of amplicon.  
	Tip: Use the auto pipette. 
	Mix well by using the multichannel pipette, and pipetting up and down 10 times
	Tip: Slowly pipette up and down. If you are not careful, bubbles will form and make the downstream processes much more difficult
	If bubbles do form, briefly centrifuge the plate on the plate centrifuge.  
	Incubate at room temperature for 5 - 15 minutes to bind DNA.  
	Tip: High concentrations of DNA will saturate the beads binding capacity resulting in less required incubation time.  I used 8 minutes for samples with good amplification.
	Place the plate on the magnet to pellet beads, and wait till liquid is clear.
	Tip: Shift the plate from side to side, ~6 times, on the magnet, allowing the beads to repellet on each side before shifting again.  This results is a tighter/smaller pellet, facilitates mixing, and makes it easier to perform the next step.  
	Remove supernatant, try to avoid removing any beads.
	Tip: Use two hands on the multichannel, make sure each tip is centered, and pipette slowly.
	Do not remove the plate from the magnet.  Add 180 µL of 80% ethanol.
	Tip: Make the ethanol solution the night before, and place it in the -20℃ freezer.  Then remove it right before use, and keep on ice between uses in the protocol.  This performs a better washing of the beads, while ensuring the DNA does not unbind.  
	Tip: use the auto pipette
	Immediately after finishing the ethanol addition step, carefully remove and discard the ethanol.
	Tip: use the multichannel
	Add 180 µL 80% ethanol, keeping the plate on the magnet. 
	Immediately after finishing the ethanol addition step, carefully remove and discard ALL the ethanol from the wells/tubes.  
	Tip: removing all the ethanol from each well may take 2 or 3 attempts using the multichannel.  Be patient and thorough, get it all.
	Dry the beads for 4 minutes. Should remain on magnet. 
	Tip: Use a plate rack lid, and partially cover the wells.  This prevents direct airflow onto the plate, but allows for ample evaporation of the ethanol.  
	Do not over dry!
	Tip: Move into the PCR for the final steps.  
	Remove the plate from the magnet. 
	Resuspend the beads in an appropriate volume (45 µL) of PCR-grade water. 
	Tip: After adding the PCR-grade water, shift the plate, multiple times, on the magnet again to facilitate mixing and unbinding of the DNA.
	Tip: use the auto pipette
	Remove the plate from the magnet, and incubate the plate at room temperature for 2-10 minutes.  The longer one waits the better the DNA recovery.  
	Tip: Every couple minutes, quickly place the plate on the magnet, shift it a couple times, and remove it from the magnet to facilitate mixing.  
	Place the plate on the magnet.  Incubate until clear.  
	Tip: Shift the plate again to obtain a better pellet.
	Transfer the clear supernatant to a new plate.  
	If a small amount of beads are transferred during this step that is OK.
	Samples are ready for storage and downstream applications.

80% Ethanol Solution. 
The written bead cleanup protocol requires a minimum of 35 mL of 80% ethanol per 96 well plate.  
	Get 200 proof ethanol from the flammables cabinet by the gas station.
	Use a serological pipette, and pipette 28 ml of 200 proof ethanol into a 50 ml falcon tube.
	In the PCR hood, pipette 7 mL of PCR grade water into the same falcon tube.
	Vortex to mix, and ready for use.
	Can also place in -20℃ freezer.  

PCR Barcoding
	Start the UV timer on the PCR hood. 
	Turn a thermocycler on, and select the program closes to “Parada 6 cycle” 
	Check that the program is as follows: 
	 
	If the program is wrong, change it back to the above temperatures and times. 
	Press “run,” after a 5 minute preheat period the thermocycler will beep. Press “Unpause” to hold at that temperature.  
	Open 16S_Sequencing.xlsx workbook and go to the PCR_Barcoding sheet
	Enter the samples names into the plate map in the desired orientation. Match wells to what has been done in prior steps.  
	Open Barcodes_SpeaLab.xlsx workbook and go to a sheet that is unused and fill in the Barcode user column.  The sheet filled out is also the plate number of barcodes to use.  
	Be sure to match up the well numbers with those specified when filled out the PCR_Barcoding sheet from earlier. 
	Get the barcode plate that corresponds to the sheet number filled out above from the top shelf of freezer 4.  
	Get the required amount of 5 Prime Hot MasterMix from the “PCR Mastermix” box located on the top shelf of freezer 4. 
	Fill out the checkout sheet on the front of the freezer.  
	Get the aliquot of 926R reverse primer at 20 µM concentration out of the freezer.  
	Once the UV timer is done, take the required reagents and DNA solutions into the PCR hood.
	In a sterile centrifuge tube or falcon tube (depending on your number of samples)  add the specified volumes from the spreadsheet of water + 5 Prime Hot + 926R primer.  In that order.
	Vortex to mix the solution.  
	Aliquote 43.5 µL of the combined solution into each utilized well on the plate.
	Tip: use the auto pipette
	Pipette 4 µL of cleaned DNA amplicon into each corresponding well based on the designed plate map.  
	Tip: Use the multichannel pipette and match the plate maps for easy transfer.  
	Pipette up and down 10 times to facilitate mixing.  
	Uncover the barcode plate, and pipette 2.5 µL of 4 µM stock barcode solution into the matching well on the working PCR well.  
	Tip: use the multichannel pipette.  
	Recover the barcoding plate with the foil cover, being sure to get a good seal, and place back on the top shelf of freezer 4.  
	Cover the PCR plate with the clear plastic covers. 
	Use the roller and press down firmly,  Use the white plastic blade to seal round the edge of the plate and between wells.  
	Take the sealed plate to the thermocycler and press it down firmly into the metal holder. 
	Closed the lid, and tighten heat plate by turning the wheel on top of the lid.
	Tighten until firm resistance on the wheel is felt.
	Press “Start” or “Unpause” based on the model of thermocycler to begin the process.
	The run will take approximately 45 minutes, and after finishing place the samples into the 4℃ fridge until bead cleanup #2.  
	It is ok to store DNA samples at 4℃ for up to 2 weeks if the samples are to be used often.  Otherwise the samples should be stored at -20℃.
	The idea is to mitigate the number of freeze/thaw cycles that the samples go through.  

Tip: This protocol can be performed as 2x 50 µL reactions, where each sample is ran as a duplicate.  This results in more total barcoded amplicons later on in the process.  This is beneficial when dealing with samples that did not amplify well in the first PCR reactions, and trying to offset low DNA recovery after bead cleanup.  

## KAPA Bead Clean-up #2
The same protocol used for the first KAPA bead cleanup is repeated here.  If two 50 µL barcoding reactions were conducted, adjust the volumes to match a 100 µL clean up: 80 µL bead solution.  Add the 80 µL bead solution to 50 µL of barcoded amplicon on one plate.  Then, using the multichannel pipette, pipette the other 50 µL of barcoded amplicon from the second plate into the corresponding locations on the first plate and pipette mix 10 times.  One can then proceed with the KAPA bead clean protocol as before.  

## Qubit Quantification
Use the High sensitivity Qubit kit for this analysis.  The Qubit Buffer and Qubit Standards are in the fridge next to the glassware cabinet.  The Qubit Reagent is in a small labeled box in the drawer right under the PCR hood.  Always store the Qubit Reagent in the dark, because it is light sensitive.  The PCR tubes are located in the PCR hood.  The official Qubit protocol starts on page 3 of the Qubit protocol pdf. 

	Set up and label, on the top, the required number of tubes.  Include 2 for standards
	Must be 0.5 mL, clear, thin-wall PCR tubes.
	Calculate the volume of Qubit Buffer and Qubit Reagent required based on the number of samples.
	Example for 50 samples and 2 standards: 
199 µL x 52 (number of reactions) = 10.4 mLQubit Buffer required
Qubit Reagent = 52 µL => (number of samples) µL
	Tip: Calculate enough working solution for the number of samples + plus two standards + 2 extra samples.  This ensures enough working solution is made.
	Make the working solution in a plastic container by pipetting the calculated amount of Qubit Buffer into a container and then add the calculated volume of Qubit Reagent and vortex.  
	Use a centrifuge tube or falcon tube, whichever best matches the calculated volume from step 2.  Do not use a glass container.
	Pipette 190 µL into each of the tubes labeled for standards.
	Pipette 10 µL of the Qubit Standard 1 into the corresponding tube.
	Repeat step 5 for Qubit Standard 2.
	Pipette 198 µL of the working solution into each of the labeled tubes for the samples
	Tip: If one has a lot of samples, use the auto pipette.  
	Pipette 2 µL of sample into each correspondingly labeled tube.  The final volume in each tube should always be 200 µL.
	Tip: Submerge the pipette tip in the working solution, and pipette up and down 2 times to remove all sample and facilitate mixing.  
	Vortex each tube 2-3 seconds.
	Tip: if there are bubbles after vortexing, tap the tube on the counter to remove them.
	Allow the tube to incubate at room temperature for 2 minutes.  
	On the Qubit Flourometer touch screen select DNA > dsDNA High Sensitivity > Yes
	Insert Standard 1, close the lid, and press “Read”.  Repeat for Standard 2.  
	Insert sample tube and press read.  Calculate the actual concentration of the sample.
	The result is in ng/mL
	For the above volumes, to get the actual sample concentrations, move the decimal to the left one position.  This yields the concentration of the sample in ng/µL.
	Example: Qubit reading = 20.5 ng/mL, Sample Concentration = 2.05 ng/µL
	Repeat for each sample.
	Enter the values into the Normalization_workbook.xlsx on the sheet that corresponds to the plate number of barcodes used.  Also, enter the sample values into the cells that correspond to the well number on the plate.  

## Hand Normalization
After all samples that will be submitted for sequencing are quantified with known concentrations in the spreadsheet, the next step is hand normalization.  The samples are dependent on one another as you will see in the spreadsheet, with the target mass concentrations in grey. All fields in green should not be altered, and fields in grey can be changed.
	Two people should collect two sets of pipette tips. Assign one person to use the normalization spreadsheet and set volumes on the pipettes. Assign the other person to pipette each sample into the pool.
	Obtain a few 2 ml sterile microcentrifuge tubes. 
	Starting with the first sample, work down the sample list with the pipette person setting the volume, and handing the pipette to the pipettor. It helps to state, “A1, 23uL” so that the pipettor knows which well will have the volume removed.
	Pipette the stated volume from the well into the tube.  
	Continue until each plate prepped for sequencing has been pooled into the sterile centrifuge tube.
	If more than 2mL of sample will be pooled, go ahead and use multiple centrifuge tubes. The next step will mix all samples into one concentration pool for submission

## Amicon DNA Concentration
One should always use sterile centrifuge tubes for the collection of the concentrated DNA.  

	Obtain two Amicon µltra-0.5 30K Centrifugal Filter Devices. 
	Pre-wash each filter by pipetting 500 µL nuclease free water onto each filter.
	Centrifuge at 14,000 x g for 10 minutes, and discard flow through. 
	Place the rinsed filter into the provided microcentrifuge tube.
	Pipette 500 µL of normalize and pooled DNA solution onto each filter.
	Place the filter and tube into the centrifuge as depicted in the figure below, and spin at 14,000 x g for 5 minutes. 
	 
	Remove the filter, flip it upside down, and place it into a sterile 1.5 ml DNA LoBind Tube, as depicted below. Discard flow through of old centrifuge tube and set aside for later use.  
	Place the sample into the centrifuge oriented as below, and spin for 2 minutes at 1000 x g to elute sample.  
	 
	Flip the filter back around and place it into the previously used centrifuge tube and repeat steps 5 to 8 until all of the pooled DNA solution has be concentrated.  
	For the last amount of volume, if less than 500 µL, add nuclease free water until a volume of 500 µL is reached then centrifuge.  
	After all normalized DNA solution has been concentrated, pool the two concentrated samples.
	The total pooled sample volume should be ~80 µL. 
	Use the Broad Range Qubit kit to determine the final DNA concentration.
	The protocol is the same as above, but use the Qubit BR dsDNA quantification kit and select the analysis options corresponding to the broad range kit on the flourometer.  
	The sample is ready for submission.  The final DNA concentration must be at least X ng/µL.
	One can remove half of the sample, and store in the -80℃ freezer as an archive.  

## Requesting of PO, and Processing with Duke

Our current SOP is to sequence samples at the Duke Center for Genomic and Computational Biology (GCB). Before shipping your sample, you need to request a quote, and have it fully processed in the Mines purchasing system. Duke will not proceed with a sample until this is done.

1. Log into DUGSIM to create a quote- https://dugsim.net/
1. From the main screen, select “estimate cost” (https://dugsim.net/estimate_cost)
1. Choose your lab (It should automatically come up)
1. Choose your platform. For amplicon, you should choose the Illumina MiSeq (Illumina MiSeq libraries and/or sequencing)
1. Choose your library pool or product- for this protocol, “DNA-Seq (~500bp insert)” should be selected from the menu. Enter a quantity of one.
1. Choose your sequencing product- for this protocol, “MiSeq v2 250bp PE” should be selected. Enter a quantity of one
1. Click estimate cost. A quote will appear below. Scroll to the bottom of the page (“Estimate quote”), and fill out a label for the quote. Use an informative title- “AMP_01012018” would work if you were requesting the quote for an amplicon run on the 1st of January, 2018 for example.
1. Click “Request Quote”.
1. You should receive a PDF quote from Duke in 24 hours/one business day. 
1. Submit this quote to Mines for a purchase order (PO)
1. Wait
1. Once a PO is issued from Mines, log back into DUGSIM using the hyperlink given to you in the quote e-mail.
1. Advance the quote to an order- this will require you to enter the PO as a payment channel as instructed on the page. There should be a form for special instructions/requests. I usually put this in- “The library is a pooled amplicon- DO NOT SHEAR. Instead proceed with library preparation. After the library is prepared, please send the bioanalyzer trace before proceeding with sequencing. Thank you”. This gives us one last step before sequencing to make sure everything is OK.
1. Continue with instructions on the page to advance the order, and once all items are filled in, click “place order”.
1. Enter sample information in as instructed. The sample will need a name, library type (amplicon), volume, and concentration. Use the QuBit BR information obtained on the pool above for this.
1. Proceed with shipment.

## Shipping
1. Find a box and Styrofoam cooler that have shipped dry ice in the past. 
1. Ensure your concentrated DNA is in a low-binding centrifuge tube. The tube needs to be properly labeled according to Duke’s instructions provided on their submission sheet. Use a sample label that will be a strip along the tube, and a circle on the top lid. 
1. Once properly labeled, cover the tube in parafilm to ensure the lid does not pop off with pressure changes from shipping. 
1. Place the tube in an empty pipette tip box surrounded by kimwipes. Place this box in the cooler and ensure it is surrounded by dry ice. 
1. It is suggested to not ship past Thursday afternoon on the week to ensure the package is not left sitting somewhere on the weekend. Send it with standard overnight shipping.
1. To ship the box you need to take it to the FedEx Ship Center in Arvada off Marshall: 6531 W 56th Ave, Arvada, CO 80002

