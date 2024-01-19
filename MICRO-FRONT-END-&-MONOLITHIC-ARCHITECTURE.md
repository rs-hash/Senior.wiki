MICRO FRONT END

Micro front ends are the extension of the idea of - micro services in backend

In Microfront end - idea is to split monolith front end into parts - which are standalone apps with separate CI/CD, repository - which can belong to different teams, which can be integrated into one container shell

Front end is compsed from independent MFE's that can be built by different teams using different technologies

2.  Good Micro front end architecture should enforce decoupled modules, independently deployed, we can use multiple frameworks simultaneously and migrate in parts

3. Types of integration
    1. Build time integration - where we develop as seperate package and publish to repository and npm install it in container shell and use it
    2. Server side integration - when client requets, server sends the respective page
    3. iFrame integration - where we integrate 2 micro front end as iFrames
    4. Run-time integration - using Module Federation

Host and Remotes

- Container app which has both apps is called Host
- Individual MFE's which are used in this called Remotes

Module Federation

To use this app in container app - we use Module federation

process of loading seperately compiled applications at run time