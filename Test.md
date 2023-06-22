# Follow-up robustness exploration
We claim that the results obtained in this [article](https://arxiv.org/pdf/2212.00821.pdf) are beyond a mere statistical result that was achieved by particular parameters or initialization of our machine. Here we explore some examples that show the robustness of the results shown.

## Computers characteristics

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

**System:**<br>
  &nbsp;&nbsp;&nbsp;&nbsp;*Kernel:* 5.15.0-69-generic x86_64 bits: 64 <br>
  &nbsp;&nbsp;&nbsp;&nbsp;*Distro:* Ubuntu 20.04.5 LTS (Focal Fossa)<br> 
**Machine:**<br>
  &nbsp;&nbsp;&nbsp;&nbsp;*Motherboard:* ASUSTeK model: PRIME B460M-A R2.0 v: Rev 1.xx <br>
  &nbsp;&nbsp;&nbsp;&nbsp;*Info:* 10-Core model: Intel Core i9-10900K bits: 64 <br>
  &nbsp;&nbsp;&nbsp;&nbsp;*type:* MT MCP 
  L2 cache: 20.0 MiB<br> 
  &nbsp;&nbsp;&nbsp;&nbsp;*Speed:* 800 MHz min/max: 800/5300 MHz <br>
**Graphics:**<br>
  &nbsp;&nbsp;&nbsp;&nbsp;*Device-1:* Intel driver: i915 v: kernel<br> 
  &nbsp;&nbsp;&nbsp;&nbsp;*Device-2:* NVIDIA GP107GL [Quadro P620] driver: nvidia v: 515.105.01<br> 
**Drives:**<br>
  &nbsp;&nbsp;&nbsp;&nbsp;*Local Storage:* total: 4.55 TiB used: 150.65 GiB (3.2%) <br>
  &nbsp;&nbsp;&nbsp;&nbsp;*ID-1:* /dev/nvme0n1 vendor: Kingston model: SNVS1000G size: 931.51 GiB <br>
  &nbsp;&nbsp;&nbsp;&nbsp;*ID-2:* /dev/sda vendor: Seagate model: ST4000DM004-2CV104 size: 3.64 TiB <br>
**Memory:**<br>
  &nbsp;&nbsp;&nbsp;&nbsp;*RAM:* total: 62.65 GiB used: 1.58 GiB (2.5%)<br>
  &nbsp;&nbsp;&nbsp;&nbsp;*Device-2:* Controller0-DIMMA2 size: 32 GiB
    speed: 4800 MT/s type: DDR5 manufacturer: Kingston<br>
  &nbsp;&nbsp;&nbsp;&nbsp;*Device-4:* Controller1-DIMMB2 &nbsp;&nbsp;&nbsp;&nbsp;*size:* 32 GiB
    speed: 4800 MT/s type: DDR5 manufacturer: Kingston <br>


### Evolution of the trainings
Part of our interesting results was the possibility to localize and separate the models coming from two different geometries. We show a GIF for each machine & initialization as the training goes from epoch 100 to epoch 500.<br>


Here we show the animation for computer #1 and initialization #1
![space_latent_machine1_comp_1](https://github.com/enriqueescalante/heterotic_orbiencoder/assets/19498467/aaf5f2e7-5141-4181-a1b8-5e8bffe8184b)


Here we show the animation for computer #1 and initialization #2
![space_latent_machine2_comp1](https://github.com/enriqueescalante/heterotic_orbiencoder/assets/19498467/989aae72-b87d-4cc3-ae69-3af6b9f335af)


Here we show the animation for computer #2 and initialization #1
![space_latent_machine1_comp_2](https://github.com/enriqueescalante/heterotic_orbiencoder/assets/19498467/781e6ece-dae5-477a-ae60-665f12a8fc33)


Here we show the animation for computer #2 and initialization #2  

![space_latent_machine2_comp2](https://github.com/enriqueescalante/heterotic_orbiencoder/assets/19498467/6241c754-7694-4e67-b3be-ec16e3a494f0)






### Promising models location
Another very interesting feature obtained in our results is that the promising models e.g. MSSM models tend to locate near to the boundary that separates the encoded models from each geometry. This result is also present in our follow-up explorations, as the following plots show.<br>

Here we show the promising models for computer #1 and initialization #1
![viables_machine1_comp_1](https://github.com/enriqueescalante/heterotic_orbiencoder/assets/19498467/1e569def-00ef-4fd1-a9e2-17f8b00457ce)


Here we show the promising models for computer #1 and initialization #2
![viables_machine2_comp1](https://github.com/enriqueescalante/heterotic_orbiencoder/assets/19498467/22c1978b-210e-411d-a70d-15ee23c29586)


Here we show the promising models for computer #2 and initialization #1
![viables_machine1_comp1](https://github.com/enriqueescalante/heterotic_orbiencoder/assets/19498467/5ecf80bb-5344-4dba-8a1f-9a28397c92dd)

Here we show the promising models for computer #2 and initialization #2

![viables_machine2_comp2](https://github.com/enriqueescalante/heterotic_orbiencoder/assets/19498467/aab808a6-41cd-485d-8f6c-5d1dbeaaae85)
