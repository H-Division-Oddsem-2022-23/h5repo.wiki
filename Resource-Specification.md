# mass calculation
             1.mass of caster wheel=Mw=0.018kg
             2.mass of external load =Ml=0.3kg
             3.mass of tyer=Mt=0.033kg
             4.mass of motor=0.3kg
             5.density of foam sheet=0.961g/cm^3
             6.density of arcylic sheet=1.185g/cm^3
             7.volume of side of trolley=length*width*thickness
                                        =30cm*20cm*0.5cm
                                        =300cm^3
             7.mass of side of trolley=Ms=volume of side*density of foam sheet
                                         = 300cm^3*0.961g/cm^3
                                         = 288.3g
                                         = 0.2883kg
             8.volume of front side of trolley=length*width*thickness
                                              =  30cm*20cm*0.5cm
                                              =300cm^3
             9.mass of front side of trolley=Mf=volume of side*density of plastic
                                               =300*0.961g/cm^3
                                               =288.3g
                                               =0.2883kg
            10.volume of base of the trolley=length*width*thickness
                                            =30cm*20cm*0.5cm
                                            =300cm^3
            11.mass of base of the trolley=Mb=volume of base*density of plastic
                                             =300cm^3*1.185g/cm^3
                                             =355.5g
                                             =0.3555kg
# Total load
            total load=Mb+2Ms+2Mf+4Mw+Ml+4Mt+4Mm
                      =0.3555kg+0.5766kg+0.5766kg+0.072kg+0.3kg+0.132kg+1.2kg
                      =3.20376kg
# Load on each motor
              =total load/4
              =3.20376/4
              = 0.80094kg
# Force calculation
     F =0.74*total load
        0.74*0.80094kg
       = 0.5926956N
# Torque calculation
     T=  force*radius*1.5
      =  0.5926956*3.5*10^-2*1.5
       =3.1116519*10^-2
       =0.031116519N_m/0.098
       = 0.3175kg_cm 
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
          


                                                         
                                  