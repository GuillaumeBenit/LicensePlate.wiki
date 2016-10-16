You need add and edit this code in your vehicle file :

<pre><code>LicensePlate=LicensePlate or {}

LicensePlate.ModelPlates={
	["models/buggy.mdl"]={ -- vehicle model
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
}</code></pre>