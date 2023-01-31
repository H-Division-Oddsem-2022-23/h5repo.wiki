# mass calculation
             1.mass of caster wheel=Mw=0.018kg
             2.mass of external load =Ml=0.3kg
             3.mass of tyer=Mt=0.033kg
             4.mass of motor=0.3kg
             5.density of plastic=0.92g/cm^3
             6.volume of side of trolley=length*width*thickness
                                        =45.72cm*30.48cm*5.08cm
                                        =7,079.211cm^3
             7.mass of side of trolley=Ms=volume of side*density of plastic
                                         = 7,079.211cm^3*0.92g/cm^3
                                         = 6,512.87g
                                         = 6.51kg
             8.volume of front side of trolley=length*width*thickness
                                              =  30.48cm*25.90292cm*5.08cm
                                              =4,010.766cm^3
             9.mass of front side of trolley=Mf=volume of side*density of plastic
                                               =4,010.766cm^3*0.92g/cm^3
                                               =3,689.90472g
                                               =3.68kg
            10.volume of base of the trolley=length*width*thickness
                                            =45.72cm*30.48cm*5.08cm
                                            =7,079.211cm^3
            11.mass of base of the trolley=Mb=volume of base*density of plastic
                                             =7,079.211cm^3*0.92g/cm^3
                                             =6,512.87g
                                             =6.51kg
# Total load
            total load=Mb+2Ms+2Mf+4Mw+Ml+4Mt+4Mm
                      =6.51kg+12.3kg+7.36kg+0.072kg+0.3kg+0.132kg+1.2kg
                      =27.514kg
# Load on each motor
              =total load/4
              =27.514/4
              = 6.8785kg
# Force calculation
     F =0.74*total load
        0.74*6.8785kg
       = 5.09009N
# Torque calculation
     T=  force*radius*1.5
      =  5.09009*3.5*10^-2*1.5
       =26.723*10^-2
       =0.26723N_m/0.098
       = 2.726kg_cm 
So we decided to use a 60 RPM motor
# Power calcutation
         DC Motor-12V
         Ardino-5V
# For 12V Adapter
       =current for DC motor=300mA*No of DC motor
                            =300mA*4
                            =1200mA
# For 5V Adapter
         =current for  ardino=400*1.5
                             =600mA
   Power=12V*2A+5V*1A        
        =24+5
        =29watt
          


                                                         
                                  