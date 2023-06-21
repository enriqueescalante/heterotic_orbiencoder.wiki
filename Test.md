# Follow-up robustness exploration
We claim that the results obtained in this [article](https://arxiv.org/pdf/2212.00821.pdf) are beyond a mere statistical result that was achieved by particular parameters or initialization of our machine. Here we explore some examples that show the robustness of the results shown.

We present four different examples, besides the results shown in [article](https://arxiv.org/pdf/2212.00821.pdf), We trained two different computers initialized in two different ways each. The computers have the following specs.:
### Computer # 1
**System:**<br>
  	&nbsp;&nbsp;&nbsp;&nbsp;*Kernel:* 5.19.0-42-generic x86_64 bits: 64<br>
    &nbsp;&nbsp;&nbsp;&nbsp;*Distro:* Ubuntu 22.04.2 LTS (Jammy Jellyfish)<br>
**Machine:**<br>
  &nbsp;&nbsp;&nbsp;&nbsp;*Motherboard:* Micro-Star model: PRO Z790-P WIFI (MS-7E06) v: 2.0 <br>
  &nbsp;&nbsp;&nbsp;&nbsp;*Info:* 16-core (8-mt/8-st) model: 12th Gen Intel Core i9-12900KF bits: 64 <br>
    &nbsp;&nbsp;&nbsp;&nbsp;*Type:* MST AMCP 
&nbsp;&nbsp;&nbsp;&nbsp;*Cache:* L2: 14 MiB <br>
  &nbsp;&nbsp;&nbsp;&nbsp;*Speed (MHz):* avg: 2899 min/max: 800/5100:5200:3900 <br> 
**Graphics:**<br>
  &nbsp;&nbsp;&nbsp;&nbsp;*Device-1:* NVIDIA GA106 [GeForce RTX 3060 Lite Hash Rate] driver: nvidia 
    v: 515.105.01 <br>
**Drives:**<br>
  &nbsp;&nbsp;&nbsp;&nbsp;*Local Storage:* total: 931.51 GiB used: 27.68 GiB (3.0%)<br>
  &nbsp;&nbsp;&nbsp;&nbsp;*ID-1:* /dev/nvme0n1 vendor: Kingston model: SNV2S1000G size: 931.51 GiB<br>
**Swap:**<br>
   &nbsp;&nbsp;&nbsp;&nbsp;*Type:* partition size: 30.45 GiB used: 0 KiB (0.0%) <br>
 &nbsp;&nbsp;&nbsp;&nbsp;*Dev:* /dev/nvme0n1p2 <br>
**Memory:**<br>
 &nbsp;&nbsp;&nbsp;&nbsp;*Total:* 31.17 GiB used: 9.71 GiB (31.2%) <br>
 &nbsp;&nbsp;&nbsp;&nbsp;*Device-1:* ChannelA-DIMM2 size: 16 GiB speed: 2133 MT/s type: DDR4 manufacturer: G-Skill<br> 
 &nbsp;&nbsp;&nbsp;&nbsp;*Device-2:* ChannelB-DIMM2 size: 16 GiB speed: 2133 MT/s type: DDR4 manufacturer: G-Skill<br>


 
### Computer # 2

*System:*<br>
  &nbsp;&nbsp;&nbsp;&nbsp;*Kernel:* 5.15.0-69-generic x86_64 bits: 64 Console: tty 3 <br>
  &nbsp;&nbsp;&nbsp;&nbsp;*Distro:* Ubuntu 20.04.5 LTS (Focal Fossa)<br> 
*Machine:*<br>
  &nbsp;&nbsp;&nbsp;&nbsp;*Type:* Desktop System: ASUS product: N/A v: N/A <br> 
  &nbsp;&nbsp;&nbsp;&nbsp;*serial:* <superuser/root required><br> 
  &nbsp;&nbsp;&nbsp;&nbsp;*Mobo:* ASUSTeK model: PRIME B460M-A R2.0 v: Rev 1.xx <br>
  &nbsp;&nbsp;&nbsp;&nbsp;*serial:* <superuser/root required> UEFI: American Megatrends v: 0210 <br>
  &nbsp;&nbsp;&nbsp;&nbsp;*date:* 04/22/2021<br> 
*CPU:*<br>
  &nbsp;&nbsp;&nbsp;&nbsp;*Topology:* 10-Core model: Intel Core i9-10900K bits: 64 type: MT MCP 
  L2 cache: 20.0 MiB<br> 
  &nbsp;&nbsp;&nbsp;&nbsp;*Speed:* 800 MHz min/max: 800/5300 MHz <br> 
*Graphics:*<br>
  &nbsp;&nbsp;&nbsp;&nbsp;*Device-1:* Intel driver: i915 v: kernel<br> 
  &nbsp;&nbsp;&nbsp;&nbsp;*Device-2:* NVIDIA GP107GL [Quadro P620] driver: nvidia v: 515.105.01<br> 
  &nbsp;&nbsp;&nbsp;&nbsp;*Display:* server: X.org 1.20.13 driver: modesetting,nvidia 
  unloaded: fbdev,nouveau,vesa tty: 80x24 <br>
*Drives:*<br>
  &nbsp;&nbsp;&nbsp;&nbsp;*Local Storage:* total: 4.55 TiB used: 150.65 GiB (3.2%) <br>
  &nbsp;&nbsp;&nbsp;&nbsp;*ID-1:* /dev/nvme0n1 vendor: Kingston model: SNVS1000G size: 931.51 GiB <br>
  &nbsp;&nbsp;&nbsp;&nbsp;*ID-2:* /dev/sda vendor: Seagate model: ST4000DM004-2CV104 size: 3.64 TiB <br>
*Info:*<br>
  &nbsp;&nbsp;&nbsp;&nbsp;*Processes:* 373 Uptime: 69d 5h 55m Memory: 31.17 GiB used: 9.84 GiB (31.6%) <br>
  &nbsp;&nbsp;&nbsp;&nbsp;*Init:* systemd runlevel: 5 Shell: python3 inxi: 3.0.38 <br>


### Evolution of the trainings
Part of our interesting results was the possibility to localize and separate the models coming from two different geometries. We show a GIF for each machine & initialization as the training goes from epoch 100 to epoch 500.<br>
[initialization #1 machine #1]{}
![space_latent_machine1_comp_1](https://github.com/enriqueescalante/heterotic_orbiencoder/assets/19498467/d3cdb467-b6aa-48e6-b033-7e799b2b2bed)

Here we show the animation for machine #1 and initialization #1
[initialization #2 machine #1]{}
![space_latent_machine2_comp1](https://github.com/enriqueescalante/heterotic_orbiencoder/assets/19498467/e0f49058-158c-449b-9171-0502072651dc)



Here we show the animation for machine #1 and initialization #2

[initialization #1 machine #2]{}

![space_latent_machine1_comp_2](https://github.com/enriqueescalante/heterotic_orbiencoder/assets/19498467/781e6ece-dae5-477a-ae60-665f12a8fc33)

Here we show the animation for machine #2 and initialization #1

[initialization #2 machine #2]{}


Here we show the animation for machine #2 and initialization #2  

### Promising models location
Another very interesting feature obtained in our results is that the promising models e.g. MSSM models tend to locate near to the boundary that separates the encoded models from each geometry. This result is also present in our follow-up explorations, as the following plots show.<br>

[Machine#1 no le entendí a tu letra #1 ]{}
	
[Machine#1 no le entendí a tu letra #2 ]{}


[Machine#2 no le entendí a tu letra #2 ]{}


[Machine#2 no le entendí a tu letra #2 ]{}