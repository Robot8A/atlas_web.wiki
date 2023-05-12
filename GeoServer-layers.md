Layers are stored as database views.

### acc_all
`SELECT bzt_id, name, geom, value, value_desc FROM public.accessibility join public.bezirksteile on public.accessibility.bzt_id = public.bezirksteile.id WHERE public.accessibility.user = '%user%' AND public.accessibility.amenity = '%amenity%' AND public.accessibility.mot = '%mot%'`

### acc_hilo
`with pop_quart as (
	select quart from quartiles_hilo where "table_name" = 'population'
), pop_breakpoint as (
	select percentile_cont((select * from pop_quart))
	within group ( order by "value" ) from population where "user" = '%user%'
), pop_hilo as (
	select bzt_id, "value", value_desc, 
		CASE
		WHEN "value" > (select * from pop_breakpoint) THEN 'High'
		ELSE 'Low'
		END AS hilo,
		(select * from pop_breakpoint) AS pop_breakpoint_value,
		(select * from pop_quart) AS pop_breakpoint_quart
	from population where "user" = '%user%'
), acc_quart as (
	select quart from quartiles_hilo where "table_name" = 'accessibility'
), acc_breakpoint as (
	select percentile_cont((select * from acc_quart))
	within group ( order by "value" ) from accessibility where "user" = '%user%' and "mot" = '%mot%' and "amenity" = '%amenity%'
), acc_hilo as (
	select bzt_id, "value", value_desc, 
		CASE
		WHEN "value" > (select * from acc_breakpoint) THEN 'High'
		ELSE 'Low'
		END AS hilo,
		(select * from acc_breakpoint) AS acc_breakpoint_value,
		(select * from acc_quart) AS acc_breakpoint_quart
	from accessibility where "user" = '%user%' and "mot" = '%mot%' and "amenity" = '%amenity%'
), total as (
	select pop_hilo.bzt_id as "bzt_id", pop_hilo."value" as value_pop, pop_hilo.value_desc as value_desc_pop, pop_hilo."hilo" as hilo_pop, acc_hilo."value" as value_acc, acc_hilo.value_desc as value_desc_acc, acc_hilo."hilo" as hilo_acc,
	pop_breakpoint_value, pop_breakpoint_quart, acc_breakpoint_value, acc_breakpoint_quart
	from pop_hilo join acc_hilo on pop_hilo.bzt_id = acc_hilo.bzt_id
)
select total.*, geom, name from total join bezirksteile on total.bzt_id = bezirksteile."id"`

### all_normalized
`WITH n AS (
	SELECT * FROM
		acc_normalized NATURAL JOIN
		availability_normalized NATURAL JOIN
		behaviour_normalized NATURAL JOIN
		exposure_normalized NATURAL JOIN
		income_normalized NATURAL JOIN
		population_normalized
)
SELECT "name", geom, n.* FROM n JOIN bezirksteile b ON n.bzt_id = b.id
UNION
SELECT * FROM all_normalized_avg`

### availability
`select bzt_id, name, value, value_desc, geom from availability join bezirksteile on availability.bzt_id = bezirksteile.id where value_type='%type%'`

### availability_hilo
`with pop_quart as (
	select quart from quartiles_hilo where "table_name" = 'population'
), pop_breakpoint as (
	select percentile_cont((select * from pop_quart))
	within group ( order by "value" ) from population where "user" = '%user%'
), pop_hilo as (
	select bzt_id, "value", value_desc, 
		CASE
		WHEN "value" > (select * from pop_breakpoint) THEN 'High'
		ELSE 'Low'
		END AS hilo,
		(select * from pop_breakpoint) AS pop_breakpoint_value,
		(select * from pop_quart) AS pop_breakpoint_quart
	from population where "user" = '%user%'
), ava_quart as (
	select quart from quartiles_hilo where "table_name" = 'availability'
), ava_breakpoint as (
	select percentile_cont((select * from ava_quart))
	within group ( order by "value" ) from availability where "value_type" = '%type%'
), ava_hilo as (
	select bzt_id, "value", value_desc, 
		CASE
		WHEN "value" > (select * from ava_breakpoint) THEN 'High'
		ELSE 'Low'
		END AS hilo,
		(select * from ava_breakpoint) AS ava_breakpoint_value,
		(select * from ava_quart) AS ava_breakpoint_quart
	from availability where "value_type" = '%type%'
), total as (
	select pop_hilo.bzt_id as "bzt_id", pop_hilo."value" as value_pop, pop_hilo."value_desc" as value_desc_pop, pop_hilo."hilo" as hilo_pop, ava_hilo."value" as value_ava, ava_hilo."value_desc" as value_desc_ava, ava_hilo."hilo" as hilo_ava,
	pop_breakpoint_value, pop_breakpoint_quart, ava_breakpoint_value, ava_breakpoint_quart
	from pop_hilo join ava_hilo on pop_hilo.bzt_id = ava_hilo.bzt_id
)
select total.*, geom, name from total join bezirksteile on total.bzt_id = bezirksteile."id"`

### behaviour
`select bzt_id, name, value, value_desc, geom from behaviour join bezirksteile on behaviour.bzt_id = bezirksteile.id where value_type='%type%'`

### behaviour_hilo
`with pop_quart as (
	select quart from quartiles_hilo where "table_name" = 'population'
), pop_breakpoint as (
	select percentile_cont((select * from pop_quart))
	within group ( order by "value" ) from population where "user" = '%user%'
), pop_hilo as (
	select bzt_id, "value", value_desc, 
		CASE
		WHEN "value" > (select * from pop_breakpoint) THEN 'High'
		ELSE 'Low'
		END AS hilo,
		(select * from pop_breakpoint) AS pop_breakpoint_value,
		(select * from pop_quart) AS pop_breakpoint_quart
	from population where "user" = '%user%'
), beh_quart as (
	select quart from quartiles_hilo where "table_name" = 'behaviour'
), beh_breakpoint as (
	select percentile_cont((select * from beh_quart))
	within group ( order by "value" ) from behaviour where "value_type" = '%type%'
), beh_hilo as (
	select bzt_id, "value", value_desc,
		CASE
		WHEN "value" > (select * from beh_breakpoint) THEN 'High'
		ELSE 'Low'
		END AS hilo,
		(select * from beh_breakpoint) AS beh_breakpoint_value,
		(select * from beh_quart) AS beh_breakpoint_quart
	from behaviour where "value_type" = '%type%'
), total as (
	select pop_hilo.bzt_id as "bzt_id", pop_hilo."value" as value_pop, pop_hilo."value_desc" as value_desc_pop, pop_hilo."hilo" as hilo_pop, beh_hilo."value" as value_beh, beh_hilo."value_desc" as value_desc_beh, beh_hilo."hilo" as hilo_beh,
	pop_breakpoint_value, pop_breakpoint_quart, beh_breakpoint_value, beh_breakpoint_quart
	from pop_hilo join beh_hilo on pop_hilo.bzt_id = beh_hilo.bzt_id
)
select total.*, geom, name from total join bezirksteile on total.bzt_id = bezirksteile."id"`

### divergent
`select bzt_id, name, value, value_desc, geom from divergent join bezirksteile on divergent.bzt_id = bezirksteile.id where filter1='%filter1%' and filter2='%filter2%'`

### exposure
`select bzt_id, name, value, value_desc, geom from exposure join bezirksteile on exposure.bzt_id = bezirksteile.id where value_type='%type%'`

### exposure_hilo
`with pop_quart as (
	select quart from quartiles_hilo where "table_name" = 'population'
), pop_breakpoint as (
	select percentile_cont((select * from pop_quart))
	within group ( order by "value" ) from population where "user" = '%user%'
), pop_hilo as (
	select bzt_id, "value", value_desc,
		CASE
		WHEN "value" > (select * from pop_breakpoint) THEN 'High'
		ELSE 'Low'
		END AS hilo,
		(select * from pop_breakpoint) AS pop_breakpoint_value,
		(select * from pop_quart) AS pop_breakpoint_quart
	from population where "user" = '%user%'
), exp_quart as (
	select quart from quartiles_hilo where "table_name" = 'exposure'
), exp_breakpoint as (
	select percentile_cont((select * from exp_quart))
	within group ( order by "value" ) from exposure where "value_type" = '%type%'
), exp_hilo as (
	select bzt_id, "value", value_desc,
		CASE
		WHEN "value" > (select * from exp_breakpoint) THEN 'High'
		ELSE 'Low'
		END AS hilo,
		(select * from exp_breakpoint) AS exp_breakpoint_value,
		(select * from exp_quart) AS exp_breakpoint_quart
	from exposure where "value_type" = '%type%'
), total as (
	select pop_hilo.bzt_id as "bzt_id", pop_hilo."value" as value_pop, pop_hilo."value_desc" as value_desc_pop, pop_hilo."hilo" as hilo_pop, exp_hilo."value" as value_exp, exp_hilo."value_desc" as value_desc_exp, exp_hilo."hilo" as hilo_exp,
	pop_breakpoint_value, pop_breakpoint_quart, exp_breakpoint_value, exp_breakpoint_quart
	from pop_hilo join exp_hilo on pop_hilo.bzt_id = exp_hilo.bzt_id
)
select total.*, geom, name from total join bezirksteile on total.bzt_id = bezirksteile."id"`

### income
`select bzt_id, name, value, value_desc, geom from income join bezirksteile on income.bzt_id = bezirksteile.id where value_type='income'`

### income_hilo
`with pop_breakpoint as (
	select percentile_cont((select quart from quartiles_hilo where "table_name" = 'population'))
	within group ( order by "value" ) from population where "user" = 'tp'
), pop_hilo as (
	select bzt_id, "value", 
		CASE
		WHEN "value" > (select * from pop_breakpoint) THEN 'High'
		ELSE 'Low'
		END AS hilo
	from population where "user" = 'tp'
), inc_breakpoint as (
	select percentile_cont((select quart from quartiles_hilo where "table_name" = 'income'))
	within group ( order by "value" ) from income
), inc_hilo as (
	select bzt_id, "value", 
		CASE
		WHEN "value" > (select * from inc_breakpoint) THEN 'High'
		ELSE 'Low'
		END AS hilo
	from income
), total as (
	select pop_hilo.bzt_id as "bzt_id", pop_hilo."value" as value_pop, pop_hilo."hilo" as hilo_pop, inc_hilo."value" as value_inc, inc_hilo."hilo" as hilo_inc
	from pop_hilo join inc_hilo on pop_hilo.bzt_id = inc_hilo.bzt_id
)
select total.*, geom, name from total join bezirksteile on total.bzt_id = bezirksteile."id"`

### pois
`SELECT * FROM pois WHERE amenity = (CASE WHEN '%amenity%' != '' THEN '%amenity%' ELSE amenity END)`

### population
`select bzt_id, name, value, value_desc, geom from population join bezirksteile on population.bzt_id = bezirksteile.id where population."user"=(CASE WHEN '%user%' != '' THEN '%user%' ELSE "user" END)`

### service_areas
`SELECT * FROM public.areas WHERE amenity = (CASE WHEN '%amenity%' != '' THEN '%amenity%' ELSE "amenity" END) AND mot = (CASE WHEN '%mot%' != '' THEN '%mot%' ELSE "mot" END)`