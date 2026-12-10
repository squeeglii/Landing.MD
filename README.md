# Lite Portfolio Highlights

Here's a collection of the projects that I am most proud of and that best show off my technical approach & range.

Each project has an in-depth breakdown in its own readme, and I have further included a short paragraph with keywords 
as introductions.


### [SpudEngine](https://github.com/squeeglii/SpudEngine)

> Vulkan, Framework, 3D, Java, Rendering, Geometry Shaders, GLSL, Concurrency, Pipelines, Blender, Profiling, Optimisation, Uniforms

I built this project as the basis for my 3rd-year university dissertation, intending to create a more optimal method of rendering
the recursive effect of ["Portals"](https://en.wikipedia.org/wiki/Portal_(series)#Gameplay). It diverged from the traditional approach 
of recursively using the stencil buffer across multiple render passes, instead using newer techniques like geometry shaders 
and sub-passes to achieve the same visual effect with a heavier use of concurrency. Experimenting with these newer techniques resulted
in 3 distinct renderer implementations. These used a shared core for an entity-oriented scene representation, managing asset loading 
& Vulkan boilerplate, then split into their respective shader pipelines, using a reusable set of components to manage those pipelines
under Vulkan.

The technical write-up of this project includes in-depth profiling of each iteration of the renderer I built, along with details
on how they architecturally differ.

### [BridgingMod](https://github.com/squeeglii/BridgingMod)
> Plugin, Java, OpenGL, Compatibility, Rendering, QoL, Gradle, Git, JSON, Mixins, Buildscripts

This project started as a fix to a complaint. In previous experiences with modded Minecraft, I was used to a feature that 
made building quicker and more user-friendly, so I ported it to newer versions on a modern modding toolchain. Since then, I have
recursively improved the feel of the feature through rendering additions, better targeting algorithms, and optional features
enabled through a config, growing a personal passion project into a project that improves the experience of millions. 

This is by far my most impactful project in terms of reach. Being in front of so many users has enabled me to iterate upon 
the core Bridging feature so that it suits the widest range of people. This exposure has pushed improvements in its resilience 
through better testing, compatibility with other modifications, and structural improvements to make it easier to iterate on for
larger features in the future.

The install counts for this project are the combination of:

[![Modrinth](https://img.shields.io/modrinth/dt/lO3s8hjs?logo=modrinth&style=flat-square)](https://modrinth.com/mod/bridging-mod)
[![Curseforge](https://cf.way2muchnoise.eu/short_533942.svg?badge_style=flat)](https://www.curseforge.com/minecraft/mc-mods/bridging-mod)


### [SensorHub Ingest](https://github.com/CM4301-SensorCare/sensorhub-lib)
> Backend, Python, MariaDB, SQL, REST APIs, Flask, Data Flows, SCTP, Networking, HTTP, ESP32

This project is a component within a larger team project, set out with the goal of building a privacy-preserving multi-sensor activity 
monitor. This component facilitated that goal by acting as an in-home hub for the ESP32-based sensors, handling data ingest via sockets
with an SCTP-like protocol, processing & storing it for batching, and then uploading the batched data to the remote backend via a REST API. 
While the project had low limits defined functional requirements for scalability, these were pushed in testing to enable expansions on 
the project to handle high volumes of data, maintaining a degree of fault tolerance in its data flows.

While that component was my focus, I further contributed to the wider project's [REST API](https://github.com/CM4301-SensorCare/dummy-api) 
to integrate the local components with the frontend dashboard and the cloud database instance. Specifically, I implemented the
flow of sensor pairing, integrated the production database instance via an adapter pattern, and performed fixes to adhere to
our specification.


### [Dislink](https://github.com/squeeglii/Dislink)
> Backend, Java, MySQL, MariaDB, Transactions, Concurrency, YAML, GDPR, REST APIs, Discord JDA, Caching

This project was built bespoke to handle authentication & whitelisting for a university society's Minecraft server, using Discord
accounts & their associated permissions as an entitlement for access to the game server. It generated unique 3-word codes on connecting 
for the first time to be supplied to an associated command via a Discord bot. It is a lean project in terms of architecture, but it
ensures consistency in the database through compliance with ACID principles. In addition to this, its setup and usage are well documented,
with the intention of it being used across a variety of different community types.



