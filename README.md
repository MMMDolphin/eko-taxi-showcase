# Eko Taksi taxi platform (dispatch console, driver tablets and passenger app for Burgas)

Собствена платформа на таксиметрова фирма в Бургас: диспечерски пулт, приложение за шофьорите и приложение за пътника.

Eko Taksi has run a taxi company in Burgas since 2001, taking orders by phone and serving Burgas Airport with metered city trips and fixed-price resort transfers. We built it a platform it owns entirely (code, data and brand, no commission per trip and no vehicle licence) in three parts: a dispatch console with the phone built in, an app for the drivers' tablets and a passenger app. Every part sees the same order.

**Live:** https://taxi.mmm.software · **Case study:** https://saitami.bg/en/eko-taxi-burgas-passenger-app

![Dispatch console: orders by status, cars on the map and zone queues](screenshots/dispatch-console.webp)

The screenshots come from the demo company, which runs with the real company's zones, tariffs and rules and self-driving cars, so dispatchers train on the same settings.

## What it does for the client

- **Dispatch in seconds.** Orders by status on the left (car running late, on its way, customer in the car, completed), the map with the cars in the centre and zone queues, including Burgas Airport, on the right. An order goes to the first car in the zone queue; if the driver declines, it moves to the next car. A car switches queues automatically when it leaves its zone.
- **The phone is inside the console.** A call rings in an available dispatcher's headset and opens the customer's profile with recent addresses; the order is one click away. Call recordings are stored in the console.
- **Drivers keep the screens they know.** The tablet app mirrors the company's old system: login by call sign, the car assigned by the administrator, queues, waiting orders and navigation to the address. "I'm at the address" makes the company's line call the customer, so the customer's number never reaches the tablet. Updates arrive over the air, with no reinstall.
- **A passenger app with the company's own fares.** It fills in the pickup from the passenger's location and shows the fare as soon as there is a destination, using Eko Taksi's tariffs (day: 1.53 € start and 0.77 € per km; night: 1.74 € and 0.87 € per km). Airport transfers have a fixed price by passenger count, with flight number and child seat. The passenger follows the car on the map and is notified when it is 300 m away; on a pedestrian street the app says where the car will stop and how far to walk.
- **Rules and settings in one place.** A rulebook records driver penalties under the company's rules, chat reaches all cars or one driver, and airport prices, tariffs and zones are changed from the console.

The dispatch console has been live for the company since 15 October 2026. The passenger app is available from the company for testing and is being published under its own name in the App Store and Google Play.

## Key features

- Dispatch console with a live map and orders by status
- Zone queues and a Burgas Airport queue, order offered to the first car in the queue
- Phone built into the console, with call recordings stored there
- Driver tablet app with login by call sign and a countdown on incoming orders
- "I'm at the address": the company's line calls the customer, whose number stays hidden from the driver
- Rulebook with driver penalties and chat between the console and the cars
- Passenger app with metered fares from the company's tariffs
- Airport transfers at a fixed price with flight number and child seat
- Over-the-air updates, no new installation
- Demo company for dispatcher training; servers in the EU and daily backups

## Architecture

```mermaid
flowchart LR
  pax["Passenger app"] --> api["Fastify API"]
  drv["Driver tablet app"] --> api
  con["Dispatch console web"] --> api
  api --> db[("PostgreSQL")]
  api --> route["OSRM routing"]
  maps["MapLibre and OpenStreetMap"] --> pax
  maps --> drv
  maps --> con
  phone["Built-in telephony LiveKit"] --> con
  ota["EAS Update"] -- "over the air updates" --> drv
  ota --> pax
```

## Stack

- **Apps:** React Native, Expo, TypeScript, EAS Update
- **Console:** Next.js
- **Backend:** Fastify, PostgreSQL
- **Maps and routing:** MapLibre, OpenStreetMap, OSRM
- **Voice:** LiveKit

## Screenshots

<img src="screenshots/passenger-metered-fare.webp" alt="Passenger app: metered fare to Burgas Airport" width="300">

Passenger app: a trip to Burgas Airport on the meter, priced with the day tariff.

<img src="screenshots/passenger-airport-transfer.webp" alt="Passenger app: fixed price airport transfer" width="300">

Fixed-price transfer with flight number, number of passengers and child seat.

<img src="screenshots/passenger-car-arriving.webp" alt="Passenger app: the taxi is 300 m away" width="300">

The arriving car with make, colour and plate, and the notice when it is 300 m away.

<img src="screenshots/driver-incoming-order.webp" alt="Driver app: incoming order with countdown" width="300">

Driver tablet: incoming order with the distance to the address and a countdown.

![Console: day and night tariffs](screenshots/console-tariffs.webp)
The day and night tariffs that the apps use to calculate fares.

## About

Built and run by [Saitami.bg](https://saitami.bg), custom software from Sofia, Bulgaria. The source code is the client's property and lives in a private repository; this page shows the product.

More of our work: [saitami.bg/en/portfolio](https://saitami.bg/en/portfolio)
