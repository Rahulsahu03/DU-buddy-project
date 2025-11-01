# Quick Start Guide

Get up and running with the CRUD + RBAC Platform in 5 minutes!

## Step 1: Setup Database

The database tables are already created. You need to add test users manually in your Supabase dashboard.

### Add Test Users

1. Open your **Supabase Dashboard**
2. Go to **Table Editor** → **users** table
3. Click **Insert** → **Insert row**
4. Add these three users:

**Admin User:**
- email: `admin@test.com`
- password_hash: `admin123` (you can use any string for testing)
- role: `Admin`

**Manager User:**
- email: `manager@test.com`
- password_hash: `manager123` (you can use any string for testing)
- role: `Manager`

**Regular User:**
- email: `user@test.com`
- password_hash: `user123` (you can use any string for testing)
- role: `User`

> **Note**: In a production environment, you would hash passwords properly. For this demo, we're using plain text for simplicity.

## Step 2: Configure Environment

1. Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```

2. Update `.env` with your Supabase credentials:
```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
```

Find these in: **Supabase Dashboard** → **Settings** → **API**

## Step 3: Install & Run

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

Open `http://localhost:5173` in your browser!

## Step 4: Create Your First Model

1. **Login as Admin**:
   - Email: `admin@test.com`
   - Password: `admin123`

2. **Click "Create New Model"**

3. **Example: Employee Model**
   - Model Name: `Employee`
   - Table Name: `employees`
   - Owner Field: `ownerId`

4. **Add Fields**:
   - `name` (string, required)
   - `email` (string, required)
   - `department` (string)
   - `salary` (number)
   - `isActive` (boolean, default: true)
   - `hireDate` (date)

5. **Set Permissions** (defaults are good):
   - Admin: All operations
   - Manager: Create, Read, Update
   - User: Read only

6. **Click "Save & Publish Model"**

## Step 5: Add Some Data

1. Click on your **Employee** model card
2. Click **"Add Record"**
3. Fill in the form
4. Click **"Create Record"**

Repeat to add a few employees!

## Step 6: Test RBAC

1. **Logout** (click logout button)

2. **Login as Manager** (`manager@test.com` / `manager123`):
   - You can view and edit employees
   - Try to create and update records

3. **Login as User** (`user@test.com` / `user123`):
   - You can only view employees
   - Edit/Delete buttons won't appear

4. **Create records as different users**:
   - Each user will only see their own records (if owner_field is set)
   - Admin can see all records

## Example Models to Try

### 1. Product Catalog
```
Fields:
- name (string, required)
- description (string)
- price (number, required)
- inStock (boolean)
- category (string)
- launchDate (date)

RBAC:
- Admin: all
- Manager: create, read, update, delete
- User: read
```

### 2. Task Manager
```
Fields:
- title (string, required)
- description (string)
- priority (string)
- completed (boolean)
- dueDate (date)

Owner Field: ownerId

RBAC:
- Admin: all
- Manager: create, read, update, delete
- User: create, read, update (own tasks only)
```

### 3. Customer Database
```
Fields:
- name (string, required)
- email (string, required)
- phone (string)
- company (string)
- value (number)
- isActive (boolean)

RBAC:
- Admin: all
- Manager: read, update
- User: read
```

## Testing API Endpoints

You can also test the APIs directly:

```javascript
// List all models
fetch('https://your-project.supabase.co/functions/v1/model-crud/models', {
  headers: {
    'Authorization': 'Bearer YOUR_ANON_KEY'
  }
})
.then(r => r.json())
.then(console.log);

// Get records for a model
fetch('https://your-project.supabase.co/functions/v1/dynamic-crud/MODEL_ID', {
  headers: {
    'Authorization': 'Bearer YOUR_ANON_KEY',
    'X-User-Id': 'USER_ID'
  }
})
.then(r => r.json())
.then(console.log);
```

## Common Issues

### "Missing Supabase environment variables"
- Make sure `.env` file exists
- Verify variable names start with `VITE_`
- Restart dev server after changing `.env`

### "Permission denied" errors
- Check user role in database
- Verify RBAC settings on the model
- Make sure you're logged in

### Models not appearing
- Check browser console for errors
- Verify Edge Functions are deployed (check Supabase dashboard)
- Ensure model was published (published: true in database)

## Next Steps

- Explore the **full README.md** for detailed documentation
- Check **API Reference** for endpoint details
- Review **Architecture** section to understand the system
- Try building your own custom models!

## Support

Questions? Issues?
- Check the main README.md
- Review the code comments
- Test with different roles
- Experiment with the UI!

---

**Happy Building! 🚀**
