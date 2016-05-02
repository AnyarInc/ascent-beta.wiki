###What simulation problems are applicable to Ascent?
- Ascent is excellent for dynamic, highly complex, or modular time dependent systems and/or ordinary differential equations.
- Use Ascent for mixed discrete and continuous systems.
- Ascent is ideal for subjects like aerospace dynamics, lumped parameter modeling, guidance and control, as a synchronization tool for other simulation libraries . . . it is designed to be versatile.
- For system prototyping and design: Ascent allows you to easily add components and change the configurations of your systems.

###What simulation problems are NOT applicable to Ascent?</h3>
- When speed is absolutely essential and you're modeling small, static systems (fixed state space).  
For these cases we recommend the open source <a href="http://headmyshoulder.github.io/odeint-v2/" target="_blank">odeint</a> library that is also included in boost.
- For stiff differential equations. Ascent doesn't setup a Jacobian.