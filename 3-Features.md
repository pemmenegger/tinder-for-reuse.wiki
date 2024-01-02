The application primarily revolves around three entities: reclaimed building elements, collectors, and contractors. It offers functionalities for uploading, searching, and browsing these entities.

### Reclaimed Building Elements (Items)

**Search and Filter:** Users can explore items using criteria like worksheets, units, material type, health status, reuse potential, waste codes, and recycling potential. Those filter criteria are based on the French diagnostic method for building deconstruction.

![items search](https://github.com/pemmenegger/tinder-for-reuse/blob/main/screenshots/items-search.png)

**Upload:** Uploading items is straightforward through an Excel file format according to a predefined template. This template is based on the French diagnostic method for building deconstruction. The application parses the file and creates items based on the data.

![items upload](https://github.com/pemmenegger/tinder-for-reuse/blob/main/screenshots/items-upload-2.png)

### Collectors

**Search and Filter:** Locate collectors by their material preferences, waste codes, authorized vehicles, and circular strategies.

![collectors search](https://github.com/pemmenegger/tinder-for-reuse/blob/main/screenshots/collectors-search.png)

**Upload:** Collectors can register their details via an upload form.

![collectors upload](https://github.com/pemmenegger/tinder-for-reuse/blob/main/screenshots/collectors-upload.png)

### Contractors

**Search and Filter:** Find contractors by their specialization in materials, waste codes, and circular services.

![contractors search](https://github.com/pemmenegger/tinder-for-reuse/blob/main/screenshots/contractors-search.png)

**Upload:** Contractors can easily join the platform through an upload form.

![contractors upload](https://github.com/pemmenegger/tinder-for-reuse/blob/main/screenshots/contractors-upload.png)

### Matches

**Interactive Mapping:** The match feature allows users to find synergies between items, collectors, and contractors. The map visually represents all entities, refining to show only matched entities based on filter criteria. Users can click on map markers for detailed information.

![matches search](https://github.com/pemmenegger/tinder-for-reuse/blob/main/screenshots/matches-search.png)

All supported filter criteria are defined in the [types.py](https://github.com/pemmenegger/tinder-for-reuse/blob/main//backend/app/types.py) file.
