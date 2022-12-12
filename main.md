## Set up from scratch 
### Set up conda 

### Create your own environments


---
## Useful Scripts

--
## About GPUs

---

## How to install X
### gcc
Solution credit to Senthil
```
conda install gcc_linux-64==7.3
conda install gxx_linux-64==7.3
ln -s /path/to/anaconda/envs/envname/bin/x86_64-conda-cos6-linux-gnu-gcc /path/to/anaconda/envs/envname/bin/gcc
ln -s /path/to/anaconda/envs/envname/bin/x86_64-conda-cos6-linux-gnu-g++ /path/to/anaconda/envs/envname/bin/g++
````

Note: Don’t install the latest version of these packages. If I recall correctly, pytorch doesn’t support the 8.x versions of gcc/g++

