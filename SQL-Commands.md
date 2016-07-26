/*
	Spatial join to add neighborhood slug to bookings data
*/

	SELECT 
	b.cartodb_id,
	b.the_geom,
	b.fips_1,
	b.zipcode,
	b.weight,
	b.objectid,
	b.height,
	b._jaildays,
	b.arrest_age,
	b.total_bail,
	b.status,
	b.state,
	b.sex,
	b.release_re,
	b.release_da,
	b.reason_des,
	b.race,
	b.parse_1,
	b.occupation,
	b.loc_desc,
	b.housing_lo,
	b.hair_color,
	b.eyes_color,
	b.date_of_bi,
	b.city,
	b.charge_lev,
	b.charge_des,
	b.booking_lo,
	b.arrestchar,
	b.agency_des,
	b.booking_number,
	b.long,
	b.lat,
	b._sex_m,
	b._sex_f,
	b._race_w,
	b._race_p,
	b._race_o,
	b._race_j,
	b._race_i,
	b._race_h,
	b._race_f,
	b._race_c,
	b._race_b,
	b._charge_o,
	b._charge_m,
	b._charge_i,
	b._charge_f,
	b._charge_d,
	b.arrest_date,
	b.the_geom_webmercator,
	n.slug,
	n.name

	FROM lasd_2010_2015_bookings as b, la_county_neighborhood_v5 as n 
	WHERE ST_Intersects(b.the_geom, n.the_geom) 


/*
	add summarized data to neighborhoods
*/

	SELECT sum(b._jaildays) as _jaildays,slug
	FROM lasd_2010_2015_bookings_copy as b
	GROUP BY b.slug