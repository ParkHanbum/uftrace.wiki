# option for ptrace to attaching other process.
echo 0 | sudo tee /proc/sys/kernel/yama/ptrace_scope

# known issue. 
current working directory path is '/home/m/test/uftrace' 
if run uftrace with dynamic feature, we do not guarantee successful execution.
