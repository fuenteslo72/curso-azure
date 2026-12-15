curl -s $SWA_URL/config.js

// URL base de la API. Vacía = mismo origen (Codespace, a través de scripts/servir-front.js).
// En Static Web Apps se cambia por la URL HTTPS de la API en AKS (laboratorio 7).
window.APP_CONFIG = {
  API_URL: 'https://api-prueba.example.com/alumno10'
};

swa deploy --help

  Deploy using swa-cli.config.json file
  swa deploy
  swa deploy myconfig

  Print the deployment token
  swa deploy --print-token

  Deploy to a specific environment
  swa deploy --env production

curl -sI $SWA_URL

	cache-control: public, must-revalidate, max-age=30
	etag: "89692827"
	last-modified: Tue, 15 Dec 2026 17:40:23 GMT
	content-length: 1048
	strict-transport-security: max-age=10886400; includeSubDomains; preload
	referrer-policy: same-origin
	x-content-type-options: nosniff
	x-xss-protection: 1; mode=block
	x-dns-prefetch-control: off
	
curl -sI $SWA_URL/config.js

	etag: "89692827"
	last-modified: Tue, 15 Dec 2026 17:40:23 GMT
	content-length: 257
	strict-transport-security: max-age=10886400; includeSubDomains; preload
	referrer-policy: same-origin
	x-content-type-options: nosniff
	x-xss-protection: 1; mode=block
	x-dns-prefetch-control: off

