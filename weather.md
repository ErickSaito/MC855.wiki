GET /weather
QUERY PARAMS
latitude
longitude

ex: /weather?latitude=-22.8516066&longitude=-47.0875054

PAYLOAD
  ```
{
  rain: boolean;
  rain_intensity: 'normal' | 'low' | 'high' | 'intense' | 'none';
  message: string;
}
```