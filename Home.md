## github clones
* GitLab https://gitlab.com/gitlab-org/gitlab-ce/

## File format options:
* GEDCOM X https://github.com/FamilySearch/gedcomx/blob/master/specifications/file-format-specification.md
* GEDCOM X https://github.com/FamilySearch/gedcomx/blob/master/specifications/json-format-specification.md
* JSON-LD https://en.wikipedia.org/wiki/JSON-LD
* STEMMA http://www.familyhistorydata.parallaxview.co/

## Steps to run the IPFS server/client
1. Install IPFS (https://ipfs.io/docs/install/)
2. run: ipfs init
3. Add CORS headers
	* ipfs config --json API.HTTPHeaders.Access-Control-Allow-Origin '["*"]'
  * ipfs config --json API.HTTPHeaders.Access-Control-Allow-Methods '["PUT", "GET", "POST"]'
  * ipfs config --json API.HTTPHeaders.Access-Control-Allow-Credentials '["true"]'
4. Run: ipfs daemon
5. Go to http://localhost:5001/webui/
