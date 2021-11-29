# Electronics - Wiki Page
In this page I will explain the electronics. 

This is the components I used in this project and where i bought them:
<ol>
    <li><a href="https://pt.aliexpress.com/item/32932088536.html?spm=a2g0o.productlist.0.0.68925a909MHYrk&algo_pvid=6cc696c7-9637-471c-8543-6f145d4977d1&algo_exp_id=6cc696c7-9637-471c-8543-6f145d4977d1-0&pdp_ext_f=%7B%22sku_id%22%3A%2266975414208%22%7D">Arduino Uno</a></li>
    <li><a href="https://pt.aliexpress.com/item/32563483538.html?spm=a2g0s.9042311.0.0.2742b90alAP6rN">Arduino Mega</a> </li> 
    <li><a href="https://pt.aliexpress.com/item/4000587213936.html?spm=a2g0s.9042311.0.0.2742b90ayrqXwv">Step Down</a></li>
    <li><a href="https://pt.aliexpress.com/item/32517849393.html?spm=a2g0s.9042311.0.0.2742b90aAYsAQr">RF24</a></li>
    <li><a href="https://pt.aliexpress.com/item/4000389770504.html?spm=a2g0o.productlist.0.0.73a769eeenKgjY&algo_pvid=c5930a4a-d766-4869-9ca3-bf7e413c7b5d&aem_p4p_detail=202111290747152806012380547530027485460&algo_exp_id=c5930a4a-d766-4869-9ca3-bf7e413c7b5d-9&pdp_ext_f=%7B%22sku_id%22%3A%2212000021842194729%22%7D">LiPo Battery</a></li>
    <li><a href="https://pt.aliexpress.com/item/32869133659.html?spm=a2g0o.productlist.0.0.6e383f751lj4fG&algo_pvid=5415ea35-7073-421d-91b7-c5c1393ff166&algo_exp_id=5415ea35-7073-421d-91b7-c5c1393ff166-0&pdp_ext_f=%7B%22sku_id%22%3A%2267236571643%22%7D">motor and esc combo</a></li>
    <li><a href="https://pt.aliexpress.com/item/33010787343.html?spm=a2g0s.9042311.0.0.2742b90a6VPcfd">DS3235SG Servo</a></li>
    <li><a href="https://pt.aliexpress.com/item/4000468996665.html?spm=a2g0s.9042311.0.0.2742b90a6VPcfd">pca9685s</a></li>
    <li><a href="https://pt.aliexpress.com/item/4001276857056.html?spm=a2g0o.productlist.0.0.11085c5eBWR0vj&algo_pvid=f70a4380-2e9b-427e-8d1a-d99e2332ff7f&algo_exp_id=f70a4380-2e9b-427e-8d1a-d99e2332ff7f-0&pdp_ext_f=%7B%22sku_id%22%3A%2210000015576306942%22%7D">Joystick</a></li>
    <li><a href="">Push buttons</a></li>
  </ol>

<p>
The motor, esc and batterys weren't bought on those links but those have the same characteristics. 

If I decided to buy the motor again I would't choose a sensorless motor since they need speed to know it's actual position, using the back emf, so they can create the correct magnetic field rotation.
I would choose a sensored motor since they don't have jitter when accelerating from a standing point since they can calculate the required rotating magnetic field all the time.
</p>
<p >
Until this point I have no schematics for the controller since it was just made a long time ago and just upgraded as the project advanced so never had to be remade.
While for the car there is the schematic that follows with the connections needed for making the PCB.
</p>    
<p>
<img src="https://github.com/andrefdre/Autonomous_Car/blob/main/Images/Schematic_Car.jpg" width="70%" />
</p>