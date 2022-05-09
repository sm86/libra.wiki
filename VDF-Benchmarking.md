Clone this repository `git clone https://github.com/sm86/libra.git` 

open the repository `cd libra` 

Checkout benchmarking branch `git checkout vdf-benchmark` 

give permissions for the file `chmod +x vdf.sh`


For the next step, you might want to use a [tmux](https://linuxize.com/post/getting-started-with-tmux/#creating-named-tmux-sessions)/screen session. 

run the script `./vdf.sh` - this might take few hours and has to be running. The script runs different parameters of VDF - Wesolowski and Pietrzak. Lengths 128, 256, 512 and 1024. Iterations 1m, 2m, 4m, 8m, 16m, 32m, 64m, 128m, 256m, 512m, 1024m (m is millions).


Output is written into csv file `libra/ol/verifiable-delay/vdf-cli/vdf_output.csv`, please share the csv file to #sm86#0495 on discord :) 

Thank you!

