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
</detail>