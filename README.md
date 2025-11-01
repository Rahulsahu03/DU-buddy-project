# Auto-Generated CRUD + RBAC Platform

A powerful low-code internal developer platform that allows users to define data models from a web UI and automatically generates CRUD APIs, admin interfaces, and role-based access control.

## Features

- **Dynamic Model Creation**: Define data models through an intuitive web UI
- **Auto-Generated CRUD APIs**: Automatically create REST APIs for each model
- **File-Based Persistence**: Model definitions are saved as JSON files
- **Role-Based Access Control (RBAC)**: Three built-in roles with customizable permissions
- **Admin Interface**: Manage models and data through a beautiful admin panel
- **Dynamic Forms**: Automatically generated forms based on model definitions
- **Ownership Tracking**: Optional owner field for record-level permissions

## Tech Stack

- **Frontend**: React + TypeScript + Vite + Tailwind CSS
- **Backend**: Supabase (PostgreSQL + Edge Functions)
- **Icons**: Lucide React
- **Authentication**: Role-based login system

## User Roles

### 1. Admin
- Full access to all features
- Can create, publish, and manage models
- Can perform all CRUD operations on any record
- Default credentials: `admin@test.com` / `password`

### 2. Manager
- Can view all published models
- Permissions per model are configurable (default: create, read, update)
- Cannot create new models
- Default credentials: `manager@test.com` / `password`

### 3. User
- Limited access based on model permissions
- Default permission: read-only
- Can only access their own records (when ownership is enabled)
- Default credentials: `user@test.com` / `password`

## How It Works

### 1. Model Creation Flow

1. **Admin logs in** and navigates to the dashboard
2. **Clicks "Create New Model"** button
3. **Defines the model**:
   - Model Name (e.g., "Employee", "Product")
   - Table Name (auto-generated or custom)
   - Fields with types (string, number, boolean, date)
   - Owner field for record ownership
   - RBAC permissions per role
4. **Clicks "Save & Publish Model"**
5. **System automatically**:
   - Saves model definition to database
   - Writes model JSON file to `/tmp/<ModelName>.json`
   - Registers CRUD endpoints dynamically
   - Updates admin UI to show the new model

### 2. File-Based Persistence

When a model is published, the system:

1. **Creates a JSON file** with the model definition:
```json
{
  "name": "Employee",
  "table_name": "employees",
  "fields": [
    { "name": "id", "type": "string", "required": true },
    { "name": "name", "type": "string", "required": true },
    { "name": "age", "type": "number" },
    { "name": "isActive", "type": "boolean", "default": true }
  ],
  "owner_field": "ownerId",
  "rbac": {
    "Admin": ["all"],
    "Manager": ["create", "read", "update"],
    "User": ["read"]
  }
}
```

2. **Stores in database** for runtime access
3. **Enables versioning** and source control

### 3. Dynamic CRUD API Endpoints

Once a model is published, the following endpoints become available:

```
GET    /functions/v1/dynamic-crud/{modelId}           - List all records
GET    /functions/v1/dynamic-crud/{modelId}/{id}     - Get single record
POST   /functions/v1/dynamic-crud/{modelId}           - Create new record
PUT    /functions/v1/dynamic-crud/{modelId}/{id}     - Update record
DELETE /functions/v1/dynamic-crud/{modelId}/{id}     - Delete record
```

**Authentication**: All endpoints require:
- `Authorization: Bearer {SUPABASE_ANON_KEY}` header
- `X-User-Id: {userId}` header for permission checking

**Example API Call**:
```javascript
const response = await fetch(
  `${SUPABASE_URL}/functions/v1/dynamic-crud/${modelId}`,
  {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${SUPABASE_ANON_KEY}`,
      'X-User-Id': userId
    },
    body: JSON.stringify({
      name: 'John Doe',
      age: 30,
      isActive: true
    })
  }
);
```

### 4. RBAC Enforcement

The system enforces role-based permissions at multiple levels:

1. **Model-Level Permissions**: Defined during model creation
   - `all` - Full access (typically Admin)
   - `create` - Can create new records
   - `read` - Can view records
   - `update` - Can modify records
   - `delete` - Can remove records

2. **Record-Level Permissions**:
   - If `owner_field` is set, users can only access their own records
   - Admins bypass ownership checks

3. **Database-Level Security**:
   - Row Level Security (RLS) policies enforce permissions
   - Supabase Edge Functions validate user roles before operations

## Setup Instructions

### Prerequisites

- Node.js 18+ installed
- Supabase account and project

### Installation

1. **Clone the repository**:
```bash
git clone <repo-url>
cd project
```

2. **Install dependencies**:
```bash
npm install
```

3. **Configure environment variables**:

Create a `.env` file in the root directory:
```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

4. **Database is already set up** with:
   - Users table with three test accounts
   - Model definitions table
   - Dynamic records table
   - Row Level Security policies

5. **Run the development server**:
```bash
npm run dev
```

6. **Open your browser** and navigate to `http://localhost:5173`

## Usage Guide

### Creating Your First Model

1. **Login as Admin** (`admin@test.com` / `password`)

2. **Click "Create New Model"**

3. **Fill in the form**:
   - Model Name: `Product`
   - Table Name: `products` (auto-filled)
   - Owner Field: `ownerId`

4. **Add Fields**:
   - `id` (string, required) - auto-included
   - `name` (string, required)
   - `price` (number, required)
   - `inStock` (boolean)
   - `createdDate` (date)

5. **Set RBAC Permissions**:
   - Admin: All
   - Manager: Create, Read, Update
   - User: Read

6. **Click "Save & Publish Model"**

7. **Model is now live!** You can:
   - Click on the model card to manage data
   - Add, edit, delete records
   - Search through records

### Managing Data

1. **From the dashboard**, click on any model card

2. **View all records** in a table format

3. **Add new records** using the "Add Record" button

4. **Edit records** by clicking the "Edit" button

5. **Delete records** by clicking the "Delete" button

6. **Search records** using the search bar

### Testing RBAC

1. **Login as different roles** to see different permissions:
   - Admin can do everything
   - Manager can create/read/update (but not delete, if configured)
   - User can only read records

2. **Test ownership**:
   - Create records as different users
   - Login as a non-admin user
   - You'll only see your own records

## Architecture

### Frontend Components

```
src/
├── components/
│   ├── Login.tsx           # Authentication interface
│   ├── Dashboard.tsx       # Main dashboard with model list
│   ├── ModelBuilder.tsx    # Model creation form
│   ├── ModelView.tsx       # Data management for a model
│   └── RecordForm.tsx      # Dynamic form for CRUD operations
├── lib/
│   ├── supabase.ts         # Supabase client and types
│   └── auth.ts             # Authentication utilities
├── App.tsx                 # Main application component
└── main.tsx                # Application entry point
```

### Backend (Supabase)

**Database Tables**:
- `users` - User accounts with roles
- `model_definitions` - Published model schemas
- `dynamic_records` - Actual data for all models

**Edge Functions**:
- `model-crud` - Model publishing and management
- `dynamic-crud` - Generic CRUD operations for any model

**Security**:
- Row Level Security (RLS) on all tables
- Role-based policies
- Ownership validation

## API Reference

### Model Management

**Publish Model**:
```
POST /functions/v1/model-crud/publish
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "Employee",
  "table_name": "employees",
  "fields": [...],
  "owner_field": "ownerId",
  "rbac": {...}
}
```

**List Models**:
```
GET /functions/v1/model-crud/models
Authorization: Bearer {token}
```

### Dynamic CRUD

All endpoints support these headers:
- `Authorization: Bearer {SUPABASE_ANON_KEY}`
- `X-User-Id: {userId}`

**List Records**:
```
GET /functions/v1/dynamic-crud/{modelId}
```

**Get Single Record**:
```
GET /functions/v1/dynamic-crud/{modelId}/{recordId}
```

**Create Record**:
```
POST /functions/v1/dynamic-crud/{modelId}
Content-Type: application/json

{ ...record data... }
```

**Update Record**:
```
PUT /functions/v1/dynamic-crud/{modelId}/{recordId}
Content-Type: application/json

{ ...updated data... }
```

**Delete Record**:
```
DELETE /functions/v1/dynamic-crud/{modelId}/{recordId}
```

## Security Features

1. **Authentication Required**: All operations require valid authentication
2. **Role Validation**: User roles checked on every request
3. **Permission Enforcement**: RBAC rules applied to all CRUD operations
4. **Ownership Checks**: Record ownership validated when configured
5. **RLS Policies**: Database-level security ensures data isolation
6. **SQL Injection Prevention**: Parameterized queries throughout

## Extension Points

### Adding New Field Types

Edit `src/lib/supabase.ts` to add new field types:
```typescript
type: 'string' | 'number' | 'boolean' | 'date' | 'email' | 'url'
```

Update `src/components/RecordForm.tsx` to render new field types.

### Adding New Roles

1. Update database migration to add new role
2. Modify `src/lib/supabase.ts` User interface
3. Update RBAC logic in Edge Functions
4. Add role-specific UI elements

### Custom Validations

Add validation logic in:
- `src/components/RecordForm.tsx` - Client-side validation
- `supabase/functions/dynamic-crud/index.ts` - Server-side validation

## Troubleshooting

**Issue**: Models not appearing after creation
- Check browser console for errors
- Verify Supabase environment variables
- Check Edge Function logs in Supabase dashboard

**Issue**: Permission denied errors
- Verify user role is correct
- Check RBAC configuration on the model
- Ensure RLS policies are enabled

**Issue**: Cannot login
- Verify test user credentials
- Check database connection
- Review users table in Supabase

## Future Enhancements

- [ ] Field relations (foreign keys)
- [ ] Model versioning and migration system
- [ ] Audit logs for all operations
- [ ] Bulk operations (import/export CSV)
- [ ] Custom validation rules per field
- [ ] Webhooks on CRUD events
- [ ] API key generation for external access
- [ ] GraphQL endpoint generation
- [ ] Real-time updates via Supabase Realtime

## License

MIT

## Contributors

Built with ❤️ using Claude Code
