# En vivo


### Services

- [Frontend](https://github.com/federacion-de-codigo-al-vuelo/en-vivo-frontend/)
- [Backend](https://github.com/federacion-de-codigo-al-vuelo/en-vivo-backend/)
- [Co-Presence](services/copresence)


### Information Architecture

##### Site Map

- Home
- Events
- Event
- User account

##### Entities

- [User](entities/user)
- [Act](entities/act)
- [Event](entities/event)
- [Town](entities/town)
- [Country](entities/country)



## Implementation

Preferir una arquitectura de micro-servicios distribuidos?



- Sitio web
  - Backend
    - Keystone.js
      - Genera semi-automáticamente
      - API GraphQL
      - MongoDB
      
          
  - Frontend
    - vue vs. svelte
    - Gestión de contenidos desde el front

  - Servidor de Chat
