## Tables
### accessibility
|bzt_id|value|value_desc|amenity|user|mot|
|---|---|---|---|---|---|
2.6|99.99985160144303|sg_percentage|h|ng|w_700|
3.9|94|sg_percentage|cc|o65|w_700|
|...|...|...|...|...|...|

### areas
|geometry|amenity|mot|
|---|---|---|
|010600...|cc|w_700|
|010600...|f|w_700|
|...|...|...|

### availability
|bzt_id|value|value_type|value_desc|
|---|---|---|---|
|10.1|0.051027191|cycleway_density|km/ha|
|22.1|0.006623753|cycleway_density|km/ha|
|...|...|...|...|

### behaviour
|bzt_id|value|value_type|value_desc|
|---|---|---|---|
|10.1|36.8421053|bike_usage|%|
|22.1|40.8|bike_usage|%|
|...|...|...|...|

### bezirksteile
|id|area|name|geom|
|---|---|---|---|
|2.6|411253.49|Am Schlachthof|0103000...|
|15.4|7150214.46|Waldtrudering|0103000...|
|...|...|...|...|

### divergent
|bzt_id|value|value_desc|filter1|filter2|
|---|---|---|---|---|
|10.1|-57.14|P_NUTZ_PKW.GEN.DIF|gender|auto_usage|
|22.1|-22.67|P_NUTZ_PKW.GEN.DIF|gender|auto_usage|
|...|...|...|...|...|

### exposure
|bzt_id|value|value_type|value_desc|
|---|---|---|---|
|10.1|0.17|accidents|Accidents/ha/year|
|22.1|0.03|accidents|Accidents/ha/year|
|...|...|...|...|

### income
|bzt_id|value|value_type|value_desc|
|---|---|---|---|
|10.1|1600|income|€ per capita|
|22.1|1561|income|€ per capita|
|...|...|...|...|

### pois
|osm_id|name|geometry|amenity|
|---|---|---|---|
|277971324|Kieser Training|0101000...|s|
|277976227|Kieser Training|0101000...|s|
|...|...|...|...|

### population
|bzt_id|value|value_desc|user|
|---|---|---|---|
|10.1|19|pop_percentage|o65|
|22.1|17.8|pop_percentage|o65|
|...|...|...|...|

### quartiles_hilo
|table_name|quart|
|---|---|
|population|0.75|
|accessibility|0.25|
|...|...|

## Materialized views
### exposure_non_normalized
`CREATE VIEW exposure_non_normalized as
SELECT bzt_id,
MAX(CASE WHEN value_type = 'accidents' THEN value END) AS accidents,
MAX(CASE WHEN value_type = 'noise' THEN value END) AS noise,
MAX(CASE WHEN value_type = 'pollution' THEN value END) AS pollution
FROM exposure
GROUP BY bzt_id;`

### exposure_normalized
`CREATE MATERIALIZED VIEW exposure_normalized AS
SELECT bzt_id,
(MAX(accidents) OVER () - accidents) / (MAX(accidents) OVER () - MIN(accidents) OVER ()) AS value_accidents,
(MAX(noise) OVER () - noise) / (MAX(noise) OVER () - MIN(noise) OVER ()) AS value_noise,
(MAX(pollution) OVER () - pollution) / (MAX(pollution) OVER () - MIN(pollution) OVER ()) AS value_pollution
FROM exposure_non_normalized;`

### income_non_normalized
`CREATE VIEW income_non_normalized AS
SELECT bzt_id, 
MAX(value) AS income
FROM income 
GROUP BY bzt_id;`

### income_normalized
`CREATE MATERIALIZED VIEW income_normalized AS
SELECT bzt_id,
(income - MIN(income::double precision) OVER ()) / (MAX(income) OVER () - MIN(income) OVER ()) AS value_income
FROM income_non_normalized;`

### population_non_normalized
`CREATE VIEW population_non_normalized as
SELECT bzt_id,
MAX(CASE WHEN "user" = 'tp' THEN value END) AS tp,
MAX(CASE WHEN "user" = 'u18' THEN value END) AS u18,
MAX(CASE WHEN "user" = 'o65' THEN value END) AS o65,
MAX(CASE WHEN "user" = 'ng' THEN value END) AS ng
FROM population
GROUP BY bzt_id;`

### population_normalized
`CREATE MATERIALIZED VIEW population_normalized AS
SELECT bzt_id,
(tp - MIN(tp) OVER ()) / (MAX(tp) OVER () - MIN(tp) OVER ()) AS value_tp,
(u18 - MIN(u18) OVER ()) / (MAX(u18) OVER () - MIN(u18) OVER ()) AS value_u18,
(o65 - MIN(o65) OVER ()) / (MAX(o65) OVER () - MIN(o65) OVER ()) AS value_o65,
(ng - MIN(ng) OVER ()) / (MAX(ng) OVER () - MIN(ng) OVER ()) AS value_ng
FROM population_non_normalized;`

### acc_non_normalized
`CREATE VIEW acc_non_normalized as
SELECT bzt_id,
MAX(CASE WHEN amenity = 'h' THEN value END) AS h,
MAX(CASE WHEN amenity = 'e' THEN value END) AS e,
MAX(CASE WHEN amenity = 'f' THEN value END) AS f,
MAX(CASE WHEN amenity = 's' THEN value END) AS s,
MAX(CASE WHEN amenity = 'cc' THEN value END) AS cc
FROM accessibility
WHERE "user" = 'tp' AND mot = 'w_700'
GROUP BY bzt_id;`

### acc_normalized
`CREATE MATERIALIZED VIEW acc_normalized AS
SELECT bzt_id,
(h - MIN(h) OVER ()) / (MAX(h) OVER () - MIN(h) OVER ()) AS value_h,
(e - MIN(e) OVER ()) / (MAX(e) OVER () - MIN(e) OVER ()) AS value_e,
(f - MIN(f) OVER ()) / (MAX(f) OVER () - MIN(f) OVER ()) AS value_f,
(s - MIN(s) OVER ()) / (MAX(s) OVER () - MIN(s) OVER ()) AS value_s,
(cc - MIN(cc) OVER ()) / (MAX(cc) OVER () - MIN(cc) OVER ()) AS value_cc
FROM acc_non_normalized;
CREATE VIEW behaviour_non_normalized AS
SELECT bzt_id,
MAX(CASE WHEN value_type = 'walk_usage' THEN value END) AS walk_usage,
MAX(CASE WHEN value_type = 'car_sharing_usage' THEN value END) AS car_sharing_usage,
MAX(CASE WHEN value_type = 'bike_usage' THEN value END) AS bike_usage,
MAX(CASE WHEN value_type = 'pt_usage' THEN value END) AS pt_usage
FROM behaviour
GROUP BY bzt_id;`

### behaviour_normalized
`CREATE MATERIALIZED VIEW behaviour_normalized AS
SELECT bzt_id,
(walk_usage - MIN(walk_usage) OVER ()) / (MAX(walk_usage) OVER () - MIN(walk_usage) OVER ()) AS value_walk_usage,
(car_sharing_usage - MIN(car_sharing_usage) OVER ()) / (MAX(car_sharing_usage) OVER () - MIN(car_sharing_usage) OVER ()) AS value_car_sharing_usage,
(bike_usage - MIN(bike_usage) OVER ()) / (MAX(bike_usage) OVER () - MIN(bike_usage) OVER ()) AS value_bike_usage,
(pt_usage - MIN(pt_usage) OVER ()) / (MAX(pt_usage) OVER () - MIN(pt_usage) OVER ()) AS value_pt_usage
FROM behaviour_non_normalized;`

### availability_non_normalized
`CREATE VIEW availability_non_normalized AS
SELECT bzt_id,
MAX(CASE WHEN value_type = 'acc_pt' THEN value END) AS acc_pt,
MAX(CASE WHEN value_type = 'cycleway_density' THEN value END) AS cycleway_density,
MAX(CASE WHEN value_type = 'intersection_density' THEN value END) AS intersection_density
FROM availability
GROUP BY bzt_id;`

### availability_normalized
`CREATE MATERIALIZED VIEW availability_normalized AS
SELECT bzt_id,
(acc_pt - MIN(acc_pt) OVER ()) / (MAX(acc_pt) OVER () - MIN(acc_pt) OVER ()) AS value_acc_pt,
(cycleway_density - MIN(cycleway_density) OVER ()) / (MAX(cycleway_density) OVER () - MIN(cycleway_density) OVER ()) AS value_cycleway_density,
(intersection_density - MIN(intersection_density) OVER ()) / (MAX(intersection_density) OVER () - MIN(intersection_density) OVER ()) AS value_intersection_density
FROM availability_non_normalized;`
 
### availability_normalized_avg
`CREATE MATERIALIZED VIEW availability_normalized_avg AS
SELECT
SUM(value_acc_pt * value_tp) / SUM(value_tp) AS value_acc_pt,
SUM(value_cycleway_density * value_tp) / SUM(value_tp) AS value_cycleway_density,
SUM(value_intersection_density * value_tp) / SUM(value_tp) AS value_intersection_density
FROM availability_normalized
NATURAL JOIN population_normalized`

### acc_normalized_avg
`CREATE MATERIALIZED VIEW acc_normalized_avg AS
SELECT sum(acc_normalized.value_h * population_normalized.value_tp) / sum(population_normalized.value_tp) AS value_h,
sum(acc_normalized.value_e * population_normalized.value_tp) / sum(population_normalized.value_tp) AS value_e,
sum(acc_normalized.value_f * population_normalized.value_tp) / sum(population_normalized.value_tp) AS value_f,
sum(acc_normalized.value_s * population_normalized.value_tp) / sum(population_normalized.value_tp) AS value_s,
sum(acc_normalized.value_cc * population_normalized.value_tp) / sum(population_normalized.value_tp) AS value_cc 
FROM acc_normalized NATURAL JOIN population_normalized;`

### behaviour_normalized_avg
`CREATE MATERIALIZED VIEW behaviour_normalized_avg AS
SELECT sum(behaviour_normalized.value_walk_usage * population_normalized.value_tp) / sum(population_normalized.value_tp) AS value_walk_usage,
sum(behaviour_normalized.value_car_sharing_usage * population_normalized.value_tp) / sum(population_normalized.value_tp) AS value_car_sharing_usage,
sum(behaviour_normalized.value_bike_usage * population_normalized.value_tp) / sum(population_normalized.value_tp) AS value_bike_usage,
sum(behaviour_normalized.value_pt_usage * population_normalized.value_tp) / sum(population_normalized.value_tp) AS value_pt_usage
FROM behaviour_normalized NATURAL JOIN population_normalized;` 

### exposure_normalized_avg
`CREATE MATERIALIZED VIEW exposure_normalized_avg AS
SELECT sum(exposure_normalized.value_accidents * population_normalized.value_tp) / sum(population_normalized.value_tp) AS value_accidents,
sum(exposure_normalized.value_noise * population_normalized.value_tp) / sum(population_normalized.value_tp) AS value_noise,
sum(exposure_normalized.value_pollution * population_normalized.value_tp) / sum(population_normalized.value_tp) AS value_pollution
FROM exposure_normalized NATURAL JOIN population_normalized;`

### income_normalized_avg
`CREATE MATERIALIZED VIEW income_normalized_avg AS
SELECT sum(income_normalized.value_income * population_normalized.value_tp) / sum(population_normalized.value_tp) AS value_income
FROM income_normalized NATURAL JOIN population_normalized;` 

### population_normalized_avg
`CREATE MATERIALIZED VIEW population_normalized_avg AS
SELECT sum(value_tp * value_tp) / sum(value_tp) AS value_tp,
sum(value_u18 * value_tp) / sum(value_tp) AS value_u18,
sum(value_o65 * value_tp) / sum(value_tp) AS value_o65,
sum(value_ng * value_tp) / sum(value_tp) AS value_ng
FROM population_normalized;`

### all_normalized_avg
`CREATE MATERIALIZED VIEW all_normalized_avg AS
select 'Average' as "name", CAST(null AS GEOMETRY) as geom, CAST(null AS TEXT) as bzt_id, * from
population_normalized_avg cross join
income_normalized_avg cross join 
exposure_normalized_avg cross join 
behaviour_normalized_avg cross join 
availability_normalized_avg cross join 
acc_normalized_avg;`