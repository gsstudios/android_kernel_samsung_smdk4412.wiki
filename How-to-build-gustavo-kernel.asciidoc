Gustavo kernel by gsstudios 

Updated with CM13 changes

# Download repo
git clone https://github.com/gsstudios/android_kernel_samsung_smdk4412.git

# Rename local repo folder to kernel

# Change build.sh , out/ramdisk/i9100.list, kernel_defconfig and makefile hardcoded directories to your own

# Change selected directory to the kernel folder

# Run the build.sh script
bash build.sh mm 

# If successful, you should have kernel zip file and zImage file in out/zip directory

gsstudios 2016