<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img src=".github/assets/banner-dark.svg" width="100%" alt="BookingBlock: five price layers stack up, from base price to holiday.">
  </picture>
</p>

BookingBlock is the backend of a hotel booking platform. Hotel managers publish hotels and rooms and see bookings and reports. Guests search, book, add guests and pay through Stripe. Prices change with demand, so the same room costs different amounts on different dates.

![Java](https://img.shields.io/badge/Java-21-2E2A1F?logo=openjdk&logoColor=7FD1AE)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5.0-2E2A1F?logo=springboot&logoColor=7FD1AE)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-2E2A1F?logo=postgresql&logoColor=7FD1AE)
![Stripe](https://img.shields.io/badge/Stripe-Checkout-2E2A1F?logo=stripe&logoColor=F4A261)
![JWT](https://img.shields.io/badge/JWT-2E2A1F?logo=jsonwebtokens&logoColor=F4A261)

## How a booking works

```mermaid
stateDiagram-v2
    [*] --> RESERVED: POST /bookings/init (locks inventory)
    RESERVED --> GUESTS_ADDED: addGuests
    GUESTS_ADDED --> PAYMENTS_PENDING: payments (Stripe Checkout session)
    PAYMENTS_PENDING --> CONFIRMED: Stripe webhook
    CONFIRMED --> CANCELLED: cancel (refund)
```

Adding guests or paying on an old booking fails with "Booking has already expired" after 10 minutes. An `EXPIRED` status exists in the enum, but the code never sets it.

Reserving a room locks the matching inventory rows (`PESSIMISTIC_WRITE`), so two guests cannot book the last room at once.

## Dynamic pricing

`PricingService` wraps a base price in four decorators. Each one multiplies the price from the layer below.

| Layer | Rule |
|---|---|
| Base | The room's base price |
| Surge | Multiplied by the inventory row's `surgeFactor` |
| Occupancy | x1.2 when more than 80% of rooms are booked |
| Urgency | x1.15 when the date is within the next 7 days |
| Holiday | x1.25 on holiday dates |

`PricingUpdateService` recalculates prices for every hotel in batches of 100 and keeps a `HotelMinPrice` table for fast search.

## Architecture

```mermaid
flowchart LR
    C["Client"] -->|"/api/v1, JWT"| API["Controllers<br/>Auth · Hotel · Room · Booking · Inventory · User"]
    API --> SV["Services<br/>Booking · Checkout · Inventory · Hotel · Room"]
    SV --> PR["PricingService<br/>decorator chain"]
    SV --> DB[("PostgreSQL")]
    SV <-->|Checkout session| ST["Stripe"]
    ST -->|"POST /webhook/payment"| API
    SCH["Scheduled price update"] --> PR
    SCH --> DB
```

## API

All paths start with `/api/v1`. Admin routes need the `HOTEL_MANAGER` role; bookings and users need a signed-in user.

| Area | Endpoints |
|---|---|
| Auth | `POST /auth/signup`, `/auth/login`, `/auth/refresh` |
| Browse | `GET /hotels/search`, `GET /hotels/{hotelId}/info` |
| Bookings | `POST /bookings/init`, `/{bookingId}/addGuests`, `/{bookingId}/payments`, `/{bookingId}/cancel`, `/{bookingId}/status` |
| User | `GET` and `PATCH /users/profile`, `GET /users/myBookings` |
| Hotel admin | `POST`, `GET`, `PUT`, `DELETE /admin/hotels`, `PATCH /{hotelId}/activate`, `GET /{hotelId}/bookings`, `GET /{hotelId}/reports` |
| Room admin | `POST`, `GET`, `PUT`, `DELETE /admin/hotels/{hotelId}/rooms` |
| Inventory admin | `GET` and `PATCH /admin/inventory/rooms/{roomId}` |
| Stripe | `POST /webhook/payment` |

Controller screenshots from Swagger are in [Docs/Images](Docs/Images). The app also serves Swagger UI through springdoc.

## Run it locally

You need JDK 21 and PostgreSQL.

```bash
git clone https://github.com/Nayeemshaik29/BookingBlock.git
cd BookingBlock/BookingBlock
createdb BB
export DB_USERNAME=postgres DB_PASSWORD=<your password>
# also set the Stripe secret key and webhook secret named in src/main/resources/application.properties
./mvnw spring-boot:run
```

The app starts under `http://localhost:8080/api/v1`, with the schema created by Hibernate (`ddl-auto=update`).

## Known issues

- `jwt.secretKey` in `application.properties` is a literal value in the repository. Move it to an environment variable and rotate it.
- The price update job uses the cron `*/5 * * * * *`, which runs every 5 seconds, while the comment above it says "every hour".
- There is no Postman collection in the repository.

## Project structure

```
BookingBlock/src/main/java/com/example/projects/HolluxApp/
├── controller/   REST controllers
├── service/      booking, checkout, inventory, pricing update
├── strategy/     pricing decorators
├── entity/       Hotel, Room, Inventory, Booking, Guest, Payment, User, HotelMinPrice
├── repository/   Spring Data JPA, with pessimistic locks on inventory
├── security/     JWT service, filter and web security config
└── config/       CORS, mapper, Stripe
Docs/Images/        controller screenshots
```

## Author

**Shaik Nayeem Basha**, Associate Software Engineer.
[GitHub](https://github.com/Nayeemshaik29) · [LinkedIn](https://www.linkedin.com/in/nayeem-shaik29/)
