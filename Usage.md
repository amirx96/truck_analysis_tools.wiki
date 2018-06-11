# Usage Instructions

## Step 1 - Convert Bag to CSV Files

1. Ensure bag_to_csv.py has executable permissions:

`>> chmod +x bag_to_csv.py`

2. Run bag_to_csv.py on a bag file

`>> python bag_to_ccsv.py data.bag` - This may take a while depending on the size of the bag.

 ## Step 2 - Import into MATLAB

1. Run 
`set_up_workspace.m`

2. Select the folder where bag_to_csv.py stored the CSV files.

3. Once data has been loaded into MATLAB, setup_workspace.m will save the workspace into `data.mat` located in the selected folder. This will speed up the loading time should you need to re-load the data.

## Step 3 - Analysis

Plotting & Cross track error scripts are available for quick data analysis - Expanded documentation coming soon

Details about the structure/table of specific topics can be found on other wiki pages. 