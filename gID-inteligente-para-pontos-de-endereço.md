Implementando o que foi solicitado em https://github.com/AddressForAll/DCRPec/issues/2

```sql
DROP TABLE sample_point CASCADE
;
CREATE TABLE sample_point (
  city_name   text NOT NULL PRIMARY KEY,
  geom        geometry(Point, 4326) NOT NULL
);

INSERT INTO sample_point 
 SELECT 'Sao Paulo', 'POINT(-46.63331 -23.55052)'
 UNION ALL SELECT 'Rio Branco'   , 'POINT(-67.810250 -9.97472)'
 UNION ALL SELECT 'Recife'       , 'POINT(-34.881301 -8.05428)'
 UNION ALL SELECT 'Boa Vista'    , 'POINT(-60.644531 2.900391)'
 UNION ALL SELECT 'Porto Alegre' , 'POINT(-51.152344 29.97066)'
;
---
CREATE or replace FUNCTION b32ghs_to_vbit( p_val text, p_bits int DEFAULT NULL) RETURNS varbit AS $f$
 DECLARE
   ch  char;
   ret varbit := b'';
   alphabet text  := '0123456789bcdefghjkmnpqrstuvwxyz';
 BEGIN
   FOREACH ch IN ARRAY regexp_split_to_array(p_val,'') LOOP
      ret := ret || (strpos(alphabet,ch)-1)::bit(5)::varbit;
   END LOOP;
   RETURN CASE WHEN p_bits IS NULL THEN ret ELSE substring(ret,1,p_bits) END;
 END
$f$ LANGUAGE PLpgSQL IMMUTABLE;
COMMENT ON FUNCTION b32ghs_to_vbit(text,int)
  IS 'Faster base32 Geohash, string to varbit, with optional truncation. Algorithm based on strpos.'
;

CREATE or replace FUNCTION geomPoint_to_gidPrefix_vbit(p_pt geometry(Point, 4326)) RETURNS varbit
 LANGUAGE SQL IMMUTABLE PARALLEL SAFE
BEGIN ATOMIC
  SELECT (b'0'||b32ghs_to_vbit(ghs7,31)) 
  FROM (SELECT ST_GeoHash(p_pt,7)) t(ghs7);
END;
COMMENT ON FUNCTION geomPoint_to_gidPrefix_vbit
  IS 'Converts point into a binary geohash of 32-1 bits, with fist bit in zero.'
;
----
SELECT city_name, geomPoint_to_gidPrefix_vbit(geom) as prefix FROM sample_point;
```
Em seguida a cada tabela de pontos de endereços, será necessário montar seu próprio Trigger... Vamos supor que `sample_point2` seja uma tabela desse tipo.

```sql
CREATE FUNCTION trg_sample_point2_before_insert()
RETURNS trigger LANGUAGE plpgsql AS $f$
 BEGIN
    prefix_int := geomPoint_to_gidPrefix_vbit(geom_pt);
    local_serial := COALESCE(SELECT MAX(gid & (-4294967296))+1 FROM sample_point2 WHERE gid & 4294967295 = prefix_int::bigint), 1)
    NEW.id := (prefix_int || local_serial)::bigint;
    RETURN NEW;
 END;
$f$;

-- depois aprimorar para o caso de lotes...

CREATE TRIGGER sample_point2_before_insert
BEFORE INSERT ON sample_point2_before
FOR EACH ROW
EXECUTE FUNCTION trg_sample_point2_before_insert();

INSERT INTO ...RETURNING id;

