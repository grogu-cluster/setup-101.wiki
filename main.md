## Set up from scratch 
### Set up conda 

### Create your own environments


---

## Useful Scripts

---

## About GPUs

---

## How to install X
<details>
<summary>gcc</summary>

**Solution1**: install in conda, by `Senthil`
```
conda install gcc_linux-64==7.3
conda install gxx_linux-64==7.3
ln -s /path/to/anaconda/envs/envname/bin/x86_64-conda-cos6-linux-gnu-gcc /path/to/anaconda/envs/envname/bin/gcc
ln -s /path/to/anaconda/envs/envname/bin/x86_64-conda-cos6-linux-gnu-g++ /path/to/anaconda/envs/envname/bin/g++
````

Note: Don’t install the latest version of these packages. If I recall correctly, pytorch doesn’t support the 8.x versions of gcc/g++

**Solution2**: install gcc in your local directory, by `Judy`
Follow [instructions](https://r1v3rj1s.github.io/2019/08/03/Installing-gcc-without-root-privilege-in-CentOS/)

Note: 
- build gcc in a separate empty folder.
- remember to reset your path `unset LIBRARY_PATH LD_LIBRARY_PATH` as instructed.
- If you customize `CPLUS_INCLUDE_PATH`, `CPATH`, `C_INCLUDE_PATH` in your `bashrc`, remember to unset them too. Otherwise, you may encounter a bunch of undefined symbo9l error:
```    
#error "Unable to find a suitable type for HOST_WIDE_INT"
```
- Judy's recommendation: Consider removing fortan and go in configure stage, and installing gcc to `~/.local`
```
../configure --prefix=$HOME/.local --enable-languages=c,c++ --disable-multilib
```
</details>


<details>
<summary>nvcc</summary>
In case you need a full cuda package, i.e. python setup.py install. 
pytorch usually ships with (partial) cudatoolkit without nvcc and so on. You can run most of pytorch code normally. In some cases, you may want to build some cuda code by nvcc that does not come with `conda install cudatoolkit`. The error code will look smth like this: 

```
RuntimeError: The detected CUDA version (10.1) mismatches the version that was used to compile PyTorch (11.3). Please make sure to use the same CUDA versions.
```

In such case, the rule of thumb is to make nvcc version consistent with your pytorch version. 

**Solution 1**: check common installation directory such as `/usr/local/cuda*`, select one and  and make them `CUDA_HOME`.
In `bashrc`: 

```
export CUDA_HOME=/usr/local/cuda-11.7/
export PATH=$CUDA_HOME/bin:$PATH
export LD_LIBRARY_PATH=$CUDA_HOME/lib64:$LD_LIBRARY_PATH
```

You may need to reinstall pytorch that uses that particular cuda version.  If the desired nvcc version does not exist, contact SCS Help Desk/admin.

**Solution 2** 
There are some chances to install nvcc from conda [link](https://anaconda.org/nvidia/cuda-nvcc). No guarantee it'd work in your case though.  


</details>