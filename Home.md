Execute examples like so:

```
siah-laptop:~ josiah$ cd ~/src/switch
siah-laptop:switch josiah$ export PYTHONPATH=$(pwd)
siah-laptop:switch josiah$ cd examples/copperplate0/
siah-laptop:copperplate0 josiah$ python ../../switch_mod/solve.py
siah-laptop:copperplate0 josiah$ ls
README.md                inputs                   parse_table_datacmds.py  solve.pyc
ReferenceModel.py        outputs                  parse_table_datacmds.pyc
siah-laptop:copperplate0 josiah$ ls outputs/
BaseloadOperatingLevelForPeriod.tab DumpPower.tab                       load_balance.txt
BuildProj.tab                       ProjFuelUseRate.tab
DispatchProj.tab                    dispatch.txt
```