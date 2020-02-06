# Workflows
Authentication via LDAP -> HTTP(S) Basic

## Dashboard
### Searchbar
Search for terms: 'term1 term2 term3' **or** search for full text: '"term1 term2 term3"'

### Display all documents
Choose between list and card view.
Display each document in a card.
     Cardinfo: Thumbnail, Title, Author, Year, Pages
Sort by: Upload-date, Title, count_Tags, Author, count_Downloaded, bibtex_attr

### Add documents
Check if duplicate!
Additional information:
    Author
    Year (if unset does not get included in automatic bibtex)
    Title

-> generate bibtex key automatically

PDF
Web-URl
External
(ePub)
-> Trigger indexing

## Documentview
### Show/Download document
-> if possible save last visited page

### Update bibtex key
-> Critical operation may break existing papers/libraries 

### Change bibtex attributes