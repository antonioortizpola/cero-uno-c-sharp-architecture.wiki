# Monero requirements

## The basic requirements are:
- Two restful endpoints, one for the clients and other for the bank users
- Public page where some client can register and login, then create or follow up a ticket
- After the ticket is created, it is assigned to an internal operator
- The operator can ask the client for information, this interactions should be shown as a chat
- The operator can scale the ticket to a supervisor
- Once the ticket is resolved, is keep as historic for the client for three months, then is deleted
- The supervisor can see all the tickets, the operator only the one that is asigned
- Reports to check the operator efficiency will be delivered after this first requirements

## Mockups
With this requirements, the system analyst created this mockups for our first release:

### Public site
#### For sign in and sign up

![](https://github.com/antonioortizpola/cero-uno-c-sharp-architecture/blob/master/Mockups/P%C3%A1gina%20de%20bienvenida%20y%20registro.png)

#### Index for clients

![](https://github.com/antonioortizpola/cero-uno-c-sharp-architecture/blob/master/Mockups/Inicio.png)

### Internal site
#### Access to internal site

![](https://github.com/antonioortizpola/cero-uno-c-sharp-architecture/blob/master/Mockups/Acceso%20sitio%20interno.png)

#### Index for operators

![](https://github.com/antonioortizpola/cero-uno-c-sharp-architecture/blob/master/Mockups/Index%20operador.png)

#### Index for supervisors

![](https://github.com/antonioortizpola/cero-uno-c-sharp-architecture/blob/master/Mockups/Index%20supervisor.png)