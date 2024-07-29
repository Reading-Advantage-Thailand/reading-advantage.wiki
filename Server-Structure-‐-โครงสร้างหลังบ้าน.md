# Server Structure - โครงสร้างหลังบ้าน
#### (English)
### Overview
This project follows the MVC (Model View Controller) architecture to separate complex code into manageable sections. The server directory is organized as follows:

    .
    ├── ...
    ├── server                  # Server directory
    │   ├── controllers         # Directory for controllers handling various operations
    │   ├── generators          # Directory for generating various content, e.g., articles
    │   ├── handlers            # Factory for creating handlers
    │   ├── models              # Models for data structures
    │   ├── runners             # Factory for running tasks
    │   ├── services            # Directory for services handling business logic
    │   └── utils               # Utility functions and helpers
    ├── constants.ts            # File for constant values used throughout the project
    └── middlewares.ts          # File for middleware functions
    ...

#### Controllers
The `controllers` directory contains various controller files that handle incoming requests, process them, and return appropriate responses. Controllers serve as an intermediary between the client and the services or models.
```TypeScript

// Factory
export const getAllLicenses = getAlls<License>(DBCollection.LICENSES);
export const deleteLicense = deleteOne<License>(DBCollection.LICENSES);

// Specific logic
export const createLicenseKey = catchAsync(async (req: ExtendedNextRequest) => {
    const { total_licenses, subscription_level, school_name, admin_id } = await req.json();
    ...
    return NextResponse.json({
        message: "License key created successfully",
        license,
    });
});
```
> **file**: [license-controller.ts](web/controllers/article-controller.ts)

#### Generators
The `generators` directory is responsible for generating different types of content, such as articles or other dynamic data. This can include logic for creating and formatting new data entries.

#### Handlers
The `handlers` directory includes factories for creating various handlers. Handlers are responsible for executing specific tasks or operations, typically involving interaction with services or models.
```TypeScript
export const getOne = <T extends DocumentData>(collection: DBCollection) =>
    catchAsync(async (req: ExtendedNextRequest, { params: { id } }: { params: { id: string } }) => {
        const service = createFirestoreService<T>(collection);
        const doc = await service.getDoc(id);

        if (!doc) {
            return NextResponse.json({
                message: "Document not found",
            }, { status: 404 });
        }

        return NextResponse.json({
            data: doc,
        });
    });
```

#### Models
The `models` directory contains the data structures used within the application. These models represent the shape and behavior of the data stored in the database.
```TypeScript
export interface User extends DocumentData {
    id: string;
    email: string;
    display_name: string;
    role: Role;
    created_at: string; // ISO string
    updated_at: string; // ISO string
    level: number;
    email_verified: boolean;
    picture: string;
    xp: number;
    cefr_level: string;
    sign_in_provider?: string;
    expired_date: string;
    expired: boolean;
}
```

#### Runners
The `runners` directory contains factories for running specific tasks. These tasks can include scheduled operations, data processing, or other background jobs.

#### Services
The `services` directory holds the business logic of the application. Services interact with models and perform operations required by the controllers, such as database queries, data manipulation, and other core functionality.
```TypeScript
export const userService = createFirestoreService<User>(DBCollection.USERS);

export const licenseService = {
    licenses: createFirestoreService<License>(DBCollection.LICENSES),
    records: (docId: string) => createFirestoreService<LicenseRecord>(DBCollection.LICENSES, { subCollection: DBCollection.LICENSE_RECORDS, docId }),
};

export const articleService = {
    articles: createFirestoreService<Article>(DBCollection.NEWARTICLES),
    mcqs: (docId: string) => createFirestoreService<ArticleMCQuestion>(DBCollection.NEWARTICLES, { subCollection: DBCollection.NEWARTICLES_MC, docId }),
    saqs: (docId: string) => createFirestoreService<ArticleSAQuestion>(DBCollection.NEWARTICLES, { subCollection: DBCollection.NEWARTICLES_SA, docId }),
    laqs: (docId: string) => createFirestoreService<ArticleSAQuestion>(DBCollection.NEWARTICLES, { subCollection: DBCollection.NEWARTICLES_LA, docId }),
};
```

#### Utils
The `utils` directory provides utility functions and helpers that are used across different parts of the application. These can include functions for error handling, data formatting, and other common tasks.

#### Additional Files
- `constants.ts`: This file defines constant values used throughout the project.
- `middlewares.ts`: This file contains middleware functions that process requests before they reach the controllers.



