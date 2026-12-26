# Ho Chi Minh City Geospatial & Routing Lab

Mini-notebooks exploring interactive mapping, heatmaps, road-network graphs, and geodesic distance calculations around **District 10 / UEH (Ho Chi Minh City)** using Python.

## Notebooks

| Notebook | Library | Description |
| --- | --- | --- |
| [`ueh_campus_layers_map.ipynb`](./ueh_campus_layers_map.ipynb) | `folium` | Interactive multi-layer map around UEH (`FeatureGroup` toggle for schools & public places) |
| [`hcm_customer_heatmap.ipynb`](./hcm_customer_heatmap.ipynb) | `folium` (`HeatMap`) | Simulated customer density heatmap in Ho Chi Minh City |
| [`warehouse_central_map.ipynb`](./warehouse_central_map.ipynb) | `folium` | Central warehouse marker map using `CartoDB positron` tiles |
| [`district10_road_network_osmnx.ipynb`](./district10_road_network_osmnx.ipynb) | `osmnx`, `matplotlib` | Driveable road network graph extracted from OpenStreetMap for District 10, HCMC |
| [`nearest_driver_geopy.ipynb`](./nearest_driver_geopy.ipynb) | `folium`, `geopy` | Nearest-driver lookup using geodesic distance calculations |

## Author

**Nguyen Ngoc Bao Uyen** — Robotics & AI Student, CTD – UEH