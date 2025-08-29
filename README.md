# Lego Builder

# What this script does
1. Loads your inventory CSV (columns: part_num,color_id,quantity).
2. Creates/updates a Part List in your Rebrickable account with those parts.
3. Searches for candidate MOCs (fan models) with instructions within your preferred part-count range.
4. For each candidate, asks Rebrickable’s Build Engine how complete you are (what % and which parts are missing).
5. Outputs a neat CSV + HTML report of the best matches and direct links to instructions when available.

Rebrickable’s API and help pages confirm the build/matching flow and user-token auth. You’ll generate an API key, a user token, create/update part lists, and use the /users/{user_token}/build/{set_num}/ endpoint to calculate match % for sets/MOCs.
