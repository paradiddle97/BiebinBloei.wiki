De Weather API is afkomstig van weatherapi.com. Dit is een site dat real-time informatie weergeeft over het weer van een vooraf gespecificeerde locatie. Als locatie is de lengtegraad en breedtegraad van de locatie van Buurtcampus-Oost gespecificeerd. Voor de API is een token nodig, dat kan worden verkregen door een account aan te maken op de website. Er kan gebruik worden gemaakt van de gratis versie, waarmee 1 miljoen verzoeken per maand kunnen worden gestuurd naar de website. Mocht er meer nodig zijn, zijn er ook betaalde versies waarmee meer verzoeken kunnen worden verstuurd naar de website, maar de functionaliteit die wordt gebruikt in dit project komt voor in zowel de gratis als de betaalde versie.

## Werking
A.d.h.v. een back-end script kunnen er verzoeken naar de API worden verstuurd op basis van een URL waarin de API-key, lengtegraad en breedtegraad in staan vermeld. Dit wordt gefetched en het resultaat is een data-object dat kan worden omgezet naar een JSON-object. Dit object ziet er als volgt uit:

```jsx
{
  location: {
    name: 'Amsterdam',
    region: 'North Holland',
    country: 'Netherlands',
    lat: 52.36,
    lon: 4.93,
    tz_id: 'Europe/Amsterdam',
    localtime_epoch: 1718711138,
    localtime: '2024-06-18 13:45'
  },
  current: {
    last_updated_epoch: 1718711100,
    last_updated: '2024-06-18 13:45',
    temp_c: 18.3,
    temp_f: 64.9,
    is_day: 1,
    condition: {
      text: 'Light rain',
      icon: '//cdn.weatherapi.com/weather/64x64/day/296.png',
      code: 1183
    },
    wind_mph: 6.9,
    wind_kph: 11.2,
    wind_degree: 80,
    wind_dir: 'E',
    pressure_mb: 1013,
    pressure_in: 29.91,
    precip_mm: 0.25,
    precip_in: 0.01,
    humidity: 73,
    cloud: 0,
    feelslike_c: 18.3,
    feelslike_f: 64.9,
    windchill_c: 19.7,
    windchill_f: 67.4,
    heatindex_c: 19.7,
    heatindex_f: 67.4,
    dewpoint_c: 11.7,
    dewpoint_f: 53,
    vis_km: 10,
    vis_miles: 6,
    uv: 4,
    gust_mph: 11.4,
    gust_kph: 18.4,
    air_quality: {
      co: 191.9,
      no2: 15.3,
      o3: 94.4,
      so2: 1.9,
      pm2_5: 3.4,
      pm10: 4.7,
      'us-epa-index': 1,
      'gb-defra-index': 1
    }
  }
}
```