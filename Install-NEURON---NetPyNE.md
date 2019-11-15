* Download `neuron.deb` from https://www.neuron.yale.edu/neuron/download
* In console:
  * `dpkg -i neuron.deb`
  * `nrnpyenv.sh`
  * add to ~/.bashrc `PYTHONPATH=$PYTHONPATH:/usr/local/nrn/lib/python/neuron/`
  * `pip install netpyne`
  * `pip install netpyne-ui`
* Test NEURON Python in console:
  * `python`
  * `from neuron import h, gui`
  * if you see that NEURON has started - it works fine.
