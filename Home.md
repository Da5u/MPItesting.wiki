Welcome to the MPItesting wiki!

1. Why I should use || return $? with cd
	https://github.com/koalaman/shellcheck/issues/592 
	
2. POSIX Mode, why I should use #!/bin/bash
	https://www.gnu.org/software/bash/manual/html_node/Bash-POSIX-Mode.html
	https://overcoder.net/q/6056/%D1%80%D0%B0%D0%B7%D0%BD%D0%B8%D1%86%D0%B0-%D0%BC%D0%B5%D0%B6%D0%B4%D1%83-sh-%D0%B8-bash
	https://unix.stackexchange.com/questions/116584/bash-script-error-source-not-found
	https://stackoverflow.com/questions/13702425/source-command-not-found-in-sh-shell
	
3. Why I shoud use 2>&1 | tee
	https://en.wikipedia.org/wiki/Tee_(command)
	https://stackoverflow.com/questions/818255/in-the-shell-what-does-21-mean
	
4. Why Intel MPI Lib 2019 Update 9 Build date 14 oct 2020 (the latest for now)
	link for downloading https://registrationcenter-download.intel.com/akdlm/irc_nas/tec/17263/l_mpi_2019.9.304.tg, you need to have relevant Intal account for getting the latest version
	installation guide https://software.intel.com/content/www/us/en/develop/documentation/mpi-developer-guide-linux/top/installation-and-prerequisites.html
	about silent installation of Intel MPI Lib: https://registrationcenter-download.intel.com/akdlm/irc_nas/1718/INSTALL.html?lang=en&fileExt=.html#silentinstall, for now we need to use silent.cfg file, also 
		Intel MPI Benchmarks are compiled with intel MPI Lib, but you can do it separately
		https://github.com/intel/mpi-benchmarks 
		https://software.intel.com/content/www/us/en/develop/articles/intel-mpi-benchmarks.html
		https://software.intel.com/content/www/us/en/develop/documentation/imb-user-guide/top/getting-started/building-intel-mpi-benchmarks.html
5. Why mpich-3.3.2 (stable release)
	link for downloading https://www.mpich.org/downloads/
	installation guide https://www.mpich.org/static/downloads/3.3.2/mpich-3.3.2-installguide.pdf, look at README.md files provided with mpich-3.3.2.tar.gz or https://www.mpich.org/static/downloads/1.4/mpich2-1.4-README.txt
	https://wiki.mpich.org/mpich/index.php/Frequently_Asked_Questions#Q:_How_do_I_pass_environment_variables_to_the_processes_of_my_parallel_program.3F
	
6. Why /opt/ dir
	https://unix.stackexchange.com/questions/11544/what-is-the-difference-between-opt-and-usr-local
	
7. Why MPI/description/other realizations
	http://www.cc.spbu.ru/ru/node/3456
	https://ru.wikipedia.org/wiki/Message_Passing_Interface
	https://www.open-mpi.org/faq/?category=running	
	
8. Why bash calling/PATH/POSIX
	https://overcoder.net/q/6056/%D1%80%D0%B0%D0%B7%D0%BD%D0%B8%D1%86%D0%B0-%D0%BC%D0%B5%D0%B6%D0%B4%D1%83-sh-%D0%B8-bash
	https://opensource.com/article/20/6/bash-source-command
	https://www.gnu.org/software/bash/manual/html_node/Bash-POSIX-Mode.html
	https://overcoder.net/q/6056/%D1%80%D0%B0%D0%B7%D0%BD%D0%B8%D1%86%D0%B0-%D0%BC%D0%B5%D0%B6%D0%B4%D1%83-sh-%D0%B8-bash
	https://unix.stackexchange.com/questions/116584/bash-script-error-source-not-found
	https://stackoverflow.com/questions/13702425/source-command-not-found-in-sh-shell
	http://www.linfo.org/path_env_var.html#:~:text=PATH%20is%20an%20environmental%20variable,commands%20issued%20by%20a%20user
	http://www.linfo.org/path_env_var.html#:~:text=PATH%20Definition,commands%20issued%20by%20a%20user.
		PATH is defined into .bash_profile 
	
9. Why I don't you mpi-selector
	mpi-selector doesn't work for MPICH because MPICH doesn't have any *.sh file for configuration of variables (like mpivars.sh for Intel MPI Lib), 
	but i think it could work if I add my own mpivars.sh (add it to PATH), need to be checked
	tool info http://nusc.nsu.ru/wiki/doku.php/doc/mpi/mpi and http://hpc-alex.blogspot.com/2013/02/notes-about-mpi-selector.html and https://linux.die.net/man/1/mpi-selector
	how to install 
		# wget https://www.openfabrics.org/downloads/mpi-selector/mpi-selector-1.0.3.tar.gz
		# tar -zxf mpi-selector-1.0.3.tar.gz
		# rm mpi-selector-1.0.3.tar.gz
		# cd mpi-selector-1.0.3
		# ./configure /home/da5u/MPItesting/MPITest/
		# make install
		# mpi-selector --set <lib> set the default lib
		# mpi-selector --register IntelMPI --source-dir /opt/intel/compilers_and_libraries_2020.4.304/linux/mpi/intel64/bin
		# mpi-selector --list
10. General Agreement ABI  
	https://software.intel.com/content/www/us/en/develop/articles/using-intelr-mpi-library-50-with-mpich3-based-applications.html
	https://www.mpich.org/abi/

11.	How to pre-configure variables by Intel and use Benchmarks
	https://software.intel.com/content/www/us/en/develop/documentation/imb-user-guide/top/getting-started/building-intel-mpi-benchmarks.html
	https://software.intel.com/content/www/us/en/develop/documentation/get-started-with-mpi-for-linux/top/get-started-with-the-intel-mpi-library-for-intel-oneapi-on-linux-os.html
	https://software.intel.com/content/www/us/en/develop/articles/using-intelr-mpi-library-50-with-mpich3-based-applications.html
	Benchmarks parameters
		https://software.intel.com/content/www/us/en/develop/documentation/imb-user-guide/top.html
		https://software.intel.com/content/www/us/en/develop/documentation/imb-user-guide/top/benchmark-methodology/parameters-controlling-intel-mpi-benchmarks.html

12. PMI
	Process managers are basically external (typically distributed) agents that spawn and manage parallel jobs. These process managers communicate with MPICH processes using a predefined interface called as PMI (process management interface)
	"mpirun --version" link for def ipm 
		Hydra in my case
		https://stackoverflow.com/questions/24668811/process-manager-in-mpi
		https://wiki.mpich.org/mpich/index.php/Using_the_Hydra_Process_Manager
		https://wiki.mpich.org/mpich/index.php/Frequently_Asked_Questions#Q:_How_do_I_pass_environment_variables_to_the_processes_of_my_parallel_program.3F
	
13. Why testing is better to choose "mpiexec" instead for "mpirun"
	https://stackoverflow.com/questions/25287981/mpiexec-vs-mpirun; also you can check "which mpicc"	

