Welcome to the hspf wiki!

# Compilers for hspf
## Ubuntu
### 16.04
* Initial compile log with lotsa errors [compile_all.log.1](compile_all.log.1)
<pre>
apt install gcc
# replaces yum gcc-c++
apt install build-essential
apt install flex
# g77 does not exist but seems to come in with one of the above steps?
</pre>

## CentOS
### 5x
<pre>
 sudo yum install compat-gcc-34-g77 
</pre>