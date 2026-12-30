# Sambalpur historical UDISE-derived school snapshot

Source checked 2026-12-30 IST. The [India Data Portal UDISE dataset](https://ckandev.indiadataportal.com/dataset/udise/resource/457fddf1-982f-4c85-855d-5095578accc1) attributes the underlying data to the Ministry of Education's [UDISE+ school search](https://src.udiseplus.gov.in/locateSchool/schoolSearch). We queried the publisher's CKAN DataStore for `state_name=Odisha` and `district_name=Sambalpur`, ordered by the `udise_school_code`. The count query returned **1,513**, and seven paginated queries yielded **1,513 distinct non-empty school codes**. The derived [CSV](Sambalpur_Phase_11_UDISE_Historical_Schools.csv) keeps only basic school-level fields, with no student records, individual contacts, precise coordinates or rankings.

**Vintage is uncertain.** The [publisher's package metadata](https://ckandev.indiadataportal.com/api/3/action/package_show?id=udise) gives a retrieval date of 12 January 2022 and resource last-modified timestamp of 30 September 2024; those dates do not establish the underlying school academic year. We do not label this a 2025–26 or current school census. Each source-reported status, management type, board and class range is historical and must not be used as proof of present operation, recognition or availability. The source leaves block/subdistrict blank for **145** rows; we did not infer one from the school code or village.

The [candidate crosswalk](Sambalpur_Phase_11_UDISE_Name_Candidates.csv) compares the earlier 67 source records by normalized exact name only. It identifies 7 source rows with one or more same-name candidates. These are **not confirmed matches**. A missing exact-name match does not imply the school did not exist; spelling, vintage and names can differ. Match UDISE code and location with an official current source and a human reviewer before merging records.

## Reproducing the subset

Use the [CKAN SQL endpoint](https://ckandev.indiadataportal.com/api/3/action/datastore_search_sql) with a URL-encoded `sql` parameter. First run a count with the same `WHERE` condition, then retrieve this query in seven pages, substituting offsets 0, 250, 500, 750, 1000, 1250 and 1500. Counts and contents may change if the publisher replaces its data.

```sql
SELECT udise_school_code, school_name, subdistrict_name, village_name,
       management, school_category, status, class_from, class_to,
       aff_board_sec, aff_board_h_sec
FROM "457fddf1-982f-4c85-855d-5095578accc1"
WHERE LOWER(state_name) = 'odisha' AND LOWER(district_name) = 'sambalpur'
ORDER BY udise_school_code LIMIT 250 OFFSET 0
```

## Attribution and reuse

Publisher metadata identifies the package licence as [Open Data Commons Attribution License (ODC-BY)](https://opendatacommons.org/licenses/by/1-0/). Attribution: **Department of School Education and Literacy, Ministry of Education, Government of India, UDISE+; distributed by India Data Portal, Basic Details of Schools, resource `457fddf1-982f-4c85-855d-5095578accc1`; Sambalpur district subset retrieved 2026-12-30 IST; subset and field selection by Juhar SAMBALPUR.** Source and licence links are retained here and in the CSV. This permission concerns the identified dataset; it does not grant reuse rights to unrelated websites, maps or photographs. Confirm rights and current information before publication.
