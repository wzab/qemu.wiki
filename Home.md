This is a wiki for my fork of the QEMU repository.
I use QEMU for creating various virtual devices that were later converted into the FPGA-based projects.
My old paper about this application is https://dx.doi.org/10.1117/12.981877 .

Another set of virtual devices was used for teaching the students. It was possible to implement
virtual hardware hardware exposing advanced mechanisms in the OS kernel. 
The following branches serve that purpose:
* https://github.com/wzab/qemu/tree/sczr1  - for "Real-time systems" course
* https://github.com/wzab/qemu/tree/sczr2  - for "Real-time systems" course
* https://github.com/wzab/qemu/tree/ster  - for "Linux device drivers - programming fundamentals" course
* https://github.com/wzab/qemu/tree/ster2  - for "Linux device drivers - programming fundamentals" course
* https://github.com/wzab/qemu/tree/ster3  - for "Linux device drivers - programming fundamentals" course
* https://github.com/wzab/qemu/tree/sgdemo - for "Linux device drivers - programming fundamentals" course

After the COVID-19 started we have prepared a special version of QEMU https://doi.org/10.1117/12.2579423 that added the virtual GPIO connected to the GUI running on the host machine. That allowed our students to work at home with simulated embedded systems learning basics of Embedded Linux. However, that branch is not integrated (yet?) with my fork of QEMU. Instead of that it is available as Buildroot patches in the another repository: https://github.com/wzab/BR_Internet_Radio (see branches: https://github.com/wzab/BR_Internet_Radio/tree/gpio_simple_2021.02 and https://github.com/wzab/BR_Internet_Radio/tree/gpio_uboot_2021.02 for the newest developments).




