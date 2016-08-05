# Shower generator

     /opt/eee/e3sim/app/e3showers.py -e 1.E5 -n 900 -s 300100 -m 1 -o /MC/100000 > /opt/eee/e3sim.log/1.E5.300100.log 2>&1 &

     /opt/eee/e3sim/app/e3showers.py -m 1 -L 1e3 -H 2e3 -n 1000 -s 100000 -o /MC/cur/orig/3e1/ >> /MC/cur/orig/log/3e1.log 2>&1 &

# Shower generator multithreading

    /opt/eee/e3sim/app/e3showers_multithread.py -m 4 -L 6e4 -H 7e4  -n 1000 -s 100000 -o /MC/cur/orig/4e6 >> /MC/cur/orig/log/4e6.log 2>&1 &

# Converter
    /opt/eee/e3sim/app/e3corsika2root.py -s 100000 -e 109999 -i /MC/1000 > /opt/eee/e3sim.log/conv100000.log 2>&1 &

# Root Macro
    /home/eeesoft/root/bin/root -b 'muonDistribution.C("10000000",450007,1)'