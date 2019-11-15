# NEURON

* Download `neuron.deb` from https://www.neuron.yale.edu/neuron/download

* In console:
  * `dpkg -i neuron.deb`
  * `nrnpyenv.sh`
  * add to ~/.bashrc `PYTHONPATH=$PYTHONPATH:/usr/local/nrn/lib/python/neuron/`

* Test NEURON Python in console:
  * `python`
  * `from neuron import h, gui`
  * if you see that NEURON has started - it works fine

# NeuroML

* go to https://github.com/NeuroML/jNeuroML/releases and download jNeuroML.zip
* `sudo unzip jNeuroML.zip -d /usr/share`
* `sudo ln -s /usr/share/jNeuroMLJar/jnml /usr/bin/jnml`
* add to ~/.bashrc `export JNML_HOME="/usr/share/jNeuroMLJar"`

# NetPyNE


* In console:
  * `sudo apt-get install python-lxml`
  * `pip install pyneuroml`
  * `pip install netpyne`
  * `pip install netpyne-ui`

