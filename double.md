`INSERT INTO addresses1 (city_id, locality, street, building, view, lat, lng, pubdate)`
`SELECT`
	`city_id, locality, street, building, view, lat, lng, pubdate`
`FROM`
    `addresses`
`WHERE city_id = 1`
`GROUP BY`
    `street, building`
`HAVING `
    `COUNT(*) > 1`