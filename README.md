# Lwanga
# Exported from Render on 2026-12-18T14:35:57Z
version: "1"
projects:
- name: ecp-radio-relay
  environments:
  - name: Production
    services:
    - type: web
      name: ecp-radio-relay-2
      runtime: node
      repo: https://github.com/lwangajanki4-hue/ecp-radio-relay
      plan: free
      envVars:
      - key: ICECAST_PASSWORD
        sync: false
      - key: ICECAST_MOUNT
        sync: false
      - key: ICECAST_PORT
        sync: false
      - key: ICECAST_HOST
        sync: false
      region: oregon
      buildCommand: npm install
      startCommand: npm start
      autoDeployTrigger: commit
