Implementando o que foi solicitado em https://github.com/AddressForAll/DCRPec/issues/2

```sql
DROP TABLE sample_point CASCADE
;
CREATE TABLE sample_point (
  city_name   text NOT NULL PRIMARY KEY,
  geom        geometry(Point, 4326) NOT NULL
);

INSERT INTO sample_point 
 SELECT 'Sao Paulo', 'POINT(-46.6333 -23.5505)'
 UNION ALL SELECT 'Rio Branco'   , 'POINT(-67.67578125 -9.931641)'
 UNION ALL SELECT 'Recife'       , 'POINT(-34.98046875 -7.9980469)'
 UNION ALL SELECT 'Boa Vista'    , 'POINT(-60.64453125 2.90039063)'
 UNION ALL SELECT 'Porto Alegre' , 'POINT(-51.15234375 29.9707031)'
;
CREATE or replace FUNCTION b32ghs_to_vbit( p_val text ) RETURNS varbit AS $f$
 DECLARE
   ch  char;
   ret varbit := b'';
   alphabet text  := '0123456789bcdefghjkmnpqrstuvwxyz';
 BEGIN
   FOREACH ch IN ARRAY regexp_split_to_array(p_val,'') LOOP
      ret := ret || (strpos(alphabet,ch)-1)::bit(5)::varbit;
   END LOOP;
   RETURN ret;
 END
$f$ LANGUAGE PLpgSQL IMMUTABLE;
COMMENT ON FUNCTION b32ghs_to_vbit(text)
  IS 'Faster base32 Geohash, string to varbit. Algorithm based on strpos, will be faster in CPP.'
;

select *, b32ghs_to_vbit(ghs6) as bitstr from (select city_name, ST_GeoHash(geom,6) as ghs6 from sample_point) t ;

```
