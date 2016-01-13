Welcome to the OSTIA wiki!
OSTIA, a.k.a., "On-the-fly Storm Topology Inference Analysis"

USAGES

cd [PATH_TO]/OSTIA/ostia-rb/
./ostia.rb ../examples/FocusedCrawler.java tmp.json json


The main usage scenario is to run OSTIA passing as input the Streaming topology java file:
./ostia.rb <topology_file.java>


E.g. to output as dot format:
./ostia.rb ../examples/SocialsensorCrawler.java


Or to produce the graph using graphviz:
./ostia.rb ../examples/SocialsensorCrawler.java | dot -Tpng -o tmp.png && open tmp.png

targets:
very usable for the DICE consortium, e.g., for verification and consistency checking of Storm topologies