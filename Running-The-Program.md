## Running the Program <a name="running-program"></a>
   1. Login on hepgpuX via `ssh <your-username>@hepgpuX.blackett.manchester.ac.uk`
   2. Move to `cd /pc20xx-dataX/<your-username>/`
   3. Run `source auto_export.sh`
   4. Activate the python environment source `./py3.6/bin/activate`
   4. Move to `cd mphys-project/Standalone`
   5. Edit the file Gan4DS.py to change any hyperparameters. The layout maybe changed from NeuralNetworkLayout.py but is            pending to be changed to an XML specified layout in the future.
   6. When ready run `python3 Gan4DS.py`