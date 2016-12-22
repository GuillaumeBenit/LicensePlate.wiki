If you want add liscence plates to your vehicles, you need input and edit this code in your vehicle file :
```
LicensePlate=LicensePlate or {}

LicensePlate.ModelPlates={
    ["models/buggy.mdl"]={
        {
            pos=Vector(0,64.5,15),
            ang=Angle(0,180,90),
            scale=0.05
        },
        {
            pos=Vector(0,-108,20),
            ang=Angle(0,0,90),
            scale=0.05
        }
    }
}
```
Else, you need fork and edit this code and pull request your changes. For add new vehicles you need edit [LicensePlate/lua/autorun/licenseplate_veh.lua](https://github.com/GuillaumeBenit/LicensePlate/blob/master/lua/autorun/licenseplate_veh.lua).