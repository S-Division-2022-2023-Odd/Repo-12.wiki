# MOTOR SIZING

For our course project  1 DC motor and 1 servo motor is required.

*T= μ x M x g x D/2 η Here,

*μ= Coefficient of Friction

*T= Load Torque in N-m (convert it into kg-cm)

*D= Diameter of the pulley in m

*g= acceleration due to gravity

*η= Drive efficiency(assuming it as 0.9)

*P= 2 x π x N x T/60 Here,

*P= Power in watts/min

*N= Revolutions per minute(speed)

*T= Load Torque in kg-cm

| Rated RPM at 12v|Rated torqe in kg-cm at 12v|
|-------------------|---------------------------|
|1000|0.12|
|500|0.25|
|300|0.35|
|200|0.5|
|150|0.8|
|100|1.2|
|60|2|
|30|4|
|15|8|
|10|12|
|3.5|30|

For our course project we will use dc motor of 60 RPM

# BATTERY SIZING

| Sl no|Components| Quantities| operating voltage |Operating current of each component|Total current|
|--------|-------------|-------------|---------------------|-----------------------------------|-------------|
|1|DC motor|1|12v|300mA|300*1=300mA|
|2|servo motor|1|4.8v|650mA|650*1=650mA|
|3|arduino mega 2560|1|5v|100mA|100*1=100mA|
|4|2-Channel Relay module|1|5v|70mA|70*1=70mA|
|5|LED|2|3.6v|30mA|30*2=60mA|

| 12v|5v|
|------|--|
|300mA=0.3A|850mA=0.85A|

The factor of safety is 1.2

|12v|5v|
|------|--|
|0.3*1.2=0.36A|85*1.2=1.02A|