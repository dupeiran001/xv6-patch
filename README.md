# How to use
- If you found stucking at booting from disk ...

Try apply this patch to your Makefile 

<img width="711" height="224" alt="Screenshot from 2026-02-03 15-23-13" src="https://github.com/user-attachments/assets/3e3f52e5-2509-426d-ba0a-c8bbeb4bf39a" />


```sh
cd <your project repository>
wget https://github.com/dupeiran001/xv6-patch/raw/refs/heads/main/Makefile.patch
patch -p0 < Makefile.patch
```

Note that its only going to work with unmodified version of Makefile, if you have touched it, please re-download one from original github repository, and patch it.
