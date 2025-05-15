Author
Rabia Sadiq
BSIT – Enterprise Systems Project

---

### 📘 2. Wiki Page (GitHub Wiki – Home Page)

You can use this as the **first page** when you create the Wiki:

```markdown
# 🏠 Welcome to the AI Stylist App Wiki

This wiki provides technical and functional documentation for the AI-Powered Virtual Fashion Stylist web application.

---

## ✅ Completed Modules

- **User Undertone Setup**
- **Product Table with Color Metadata**
- **Undertone-to-Color Palette Mapping**
- **Rails API Integration**
- **React Frontend Display**

---

## 🧠 How It Works

- Users select their undertone (`warm`, `cool`, or `neutral`)
- A predefined palette is mapped to the undertone
- Rails controller filters products from the database that match the palette
- React frontend displays the product recommendations

---

## 🗄️ Database Schema

**Users Table**
- `id`, `name`, `email`, `undertone`

**Products Table**
- `id`, `name`, `color`, `price`, `image_url`

---

## 🔗 API Endpoint (Sample)

**GET** `/users/:id/palette`

Returns:
```json
{
  "undertone": "cool",
  "recommended_colors": ["lavender", "sky blue", "mint"],
  "products": [
    {
      "name": "Sky Blue Kurta",
      "color": "sky blue",
      "price": "Rs. 2,499",
      "image_url": "/images/skyblue.png"
    }
  ]
}
 Developer Notes
Color palette logic is written in the UsersController

Product filtering is done via ActiveRecord queries

React page /palette fetches recommendations and displays product cards