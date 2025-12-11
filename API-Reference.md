# API Reference

## Base URL
>https://api.weather-online.com/v1

## Authentication
Toutes les requêtes API nécessitent une authentification par clé API. Veuillez inclure votre clé API dans l'en-tête de la requête:
>Authorization: Bearer YOUR_API_KEY

## Endpoints
Current Weather

>GET /weather/current

Récupérer les données météorologiques actuelles pour un lieu précis.

*Paramètres*:

- lat (required): Latitude (-90 to 90)
- lon (required): Longitude (-180 to 180)
- units (optional): metric, imperial, or standard (default: metric)
- lang (optional): Language code (default: en)

*Exemple de demande*:
```bash
curl -X GET "https://api.weather-online.com/v1/weather/current?lat=48.117266&lon=-1.6777926&units=metric" \
  -H "Authorization: Bearer YOUR_API_KEY"
```
*Exemple de réponse*:
```bash
{
  "location": {
    "lat": 48.117266,
    "lon": -1.6777926,
    "name": "Betton",
    "country": "FR",
    "timezone": "Europe/Paris"
  },
  "current": {
    "timestamp": 1702303200,
    "temperature": 8.5,
    "feels_like": 6.2,
    "humidity": 82,
    "pressure": 1013,
    "wind_speed": 15.3,
    "wind_direction": 245,
    "clouds": 75,
    "visibility": 10000,
    "condition": "Partly Cloudy",
    "condition_code": "partly_cloudy"
  }
}
```
Weather Forecast
>GET /weather/forecast

Obtenez les prévisions météo jusqu'à 7 jours.

*Paramètres*:

- lat (required): Latitude (-90 to 90)
- lon (required): Longitude (-180 to 180)
- days (optional): Number of days (1-7, default: 5)
- units (optional): metric, imperial, or standard (default: metric)
- lang (optional): Language code (default: en)

*Exemple de demande*:
```bash
curl -X GET "https://api.weather-online.com/v1/weather/forecast?lat=48.117266&lon=-1.6777926&days=5" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

*Exemple de réponse*
```bash
{
  "location": {
    "lat": 48.117266,
    "lon": -1.6777926,
    "name": "Betton",
    "country": "FR"
  },
  "forecast": [
    {
      "date": "2024-12-12",
      "temperature": {
        "min": 5.2,
        "max": 11.8,
        "morning": 6.5,
        "afternoon": 11.2,
        "evening": 8.3,
        "night": 5.8
      },
      "condition": "Light Rain",
      "condition_code": "light_rain",
      "precipitation": 2.5,
      "wind_speed": 12.5,
      "humidity": 78
    }
  ]
}
```
Hourly Forecast
>GET /weather/hourly

Recevez des prévisions météo horaires jusqu'à 48 heures à l'avance.

*Paramètres*:

- lat (required): Latitude (-90 to 90)
- lon (required): Longitude (-180 to 180)
- hours (optional): Number of hours (1-48, default: 24)
- units (optional): metric, imperial, or standard

*Exemple de demande*:
```bash
curl -X GET "https://api.weather-online.com/v1/weather/hourly?lat=48.117266&lon=-1.6777926&hours=24" \
  -H "Authorization: Bearer YOUR_API_KEY"
```
Weather Alerts
>GET /weather/alerts

Recevez des alertes météo en temps réel pour un lieu donné.

*Paramètres*:

- lat (required): Latitude (-90 to 90)
- lon (required): Longitude (-180 to 180)

*Exemple de réponses*:
```bash
{
  "alerts": [
    {
      "id": "FR-MF-2024-001",
      "severity": "moderate",
      "event": "Wind Warning",
      "start": 1702303200,
      "end": 1702346400,
      "description": "Strong winds expected, gusts up to 70 km/h",
      "source": "Météo-France"
    }
  ]
}
```

Historical Weather
>GET /weather/historical

Récupérer les données météorologiques historiques.

*Paramètres*:

- lat (required): Latitude (-90 to 90)
- lon (required): Longitude (-180 to 180)
- date (required): Date in format YYYY-MM-DD
- units (optional): metric, imperial, or standard

*Exemple de demandes*:
```bash
curl -X GET "https://api.weather-online.com/v1/weather/historical?lat=48.117266&lon=-1.6777926&date=2024-12-01" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

Location Search

>GET /locations/search

Rechercher des lieux par nom.

*Paramètres*:

- q (required): Search query (city name)
- limit (optional): Maximum results (1-10, default: 5)

*Exemple de réponse*:
```bash
{
  "results": [
    {
      "name": "Betton",
      "lat": 48.117266,
      "lon": -1.6777926,
      "country": "FR",
      "state": "Brittany"
    }
  ]
}
```

<html>
<body>
<!--StartFragment--><h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">Rate Limits</h2>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1.5 [li_&amp;]:gap-1.5 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-2 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Free tier</strong>: 1,000 requests/day, 60 requests/minute</li>
<li class="whitespace-normal break-words pl-2"><strong>Basic tier</strong>: 10,000 requests/day, 600 requests/minute</li>
<li class="whitespace-normal break-words pl-2"><strong>Pro tier</strong>: 100,000 requests/day, 3,000 requests/minute</li>
</ul>

</div><!--EndFragment-->
</body>
</html>

## **Error Code**



|   Code   |  Description                            |
|:--------:|:----------------------------------------|
|200       |Success                                  |
|400       |Bad Request - Invalide Parameters        |
|401       |Unauthorized - Invalid or missing API key|
|404       |Not Found - Location not found           |
|429       |Too Many Requests - Rate limit exceeded  |
|500       |Internal Server Error                    |


Format de réponse en cas d'erreur :
```bash
{
  "error": {
    "code": 400,
    "message": "Invalid latitude value",
    "details": "Latitude must be between -90 and 90"
  }
}
```

Units

*Température*

- metric: Celsius (°C)
- imperial: Fahrenheit (°F)
 -standard: Kelvin (K)

*Vitesse du vent*

- metric: meters/second (m/s)
- imperial: miles/hour (mph)

*Pression*

*All units*: hPa (hectopascals)

Kits de développement logiciel (SDK) et bibliothèques

Les SDK officiels sont disponibles pour :

- **JavaScript/TypeScript**
- **Python**
- **Java**
- **Go**
- **Ruby**

Consultez la documentation du SDK pour plus d'informations.
