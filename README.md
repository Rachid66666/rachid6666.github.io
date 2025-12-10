# rachid6666.github.io
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Ferretería El Coso - App de Stock</title>
    
    <!-- LIBRERÍAS EXTERNAS -->
    <!-- Tailwind CSS (Estilos) -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Lucide Icons (Iconografía) -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- SweetAlert2 (Mensajes y Modales bonitos) -->
    <script src="https://cdn.jsdelivr.net/npm/sweetalert2@11"></script>

    <style>
        /* COLORES DE MARCA */
        :root {
            --brand-teal: #008080;
            --brand-gold: #A79532;
            --brand-bg: #f0f9f9;
        }
        
        body { 
            background-color: var(--brand-bg); 
            font-family: 'Segoe UI', system-ui, sans-serif;
            -webkit-tap-highlight-color: transparent;
        }

        .bg-teal-coso { background-color: var(--brand-teal); }
        .text-teal-coso { color: var(--brand-teal); }
        .border-gold-coso { border-color: var(--brand-gold); }
        .ring-gold-coso:focus { box-shadow: 0 0 0 3px rgba(167, 149, 50, 0.3); outline: none; border-color: var(--brand-gold); }
        .fade-in { animation: fadeIn 0.3s ease-in; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(5px); } to { opacity: 1; transform: translateY(0); } }
        .mobile-card {
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);
            border-radius: 12px;
            background: white;
            border: 1px solid #e2e8f0;
        }
        /* Badge para el carrito */
        .cart-badge {
            position: absolute;
            top: -5px;
            right: -5px;
            background-color: #ef4444;
            color: white;
            border-radius: 50%;
            width: 20px;
            height: 20px;
            font-size: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
        }
        /* Estilos para el scroll horizontal en móvil */
        .category-scroll {
            overflow-x: auto;
            white-space: nowrap;
            -webkit-overflow-scrolling: touch;
            scrollbar-width: none; /* Firefox */
        }
        .category-scroll::-webkit-scrollbar {
            display: none; /* Chrome, Safari, Opera */
        }
    </style>
</head>
<body class="text-slate-800 pb-20 md:pb-8">

    <div id="root"></div>

<script>
    // --- 1. BASE DE DATOS INICIAL Y CONFIGURACIÓN ---
    const CATEGORIAS = ['Todas', 'Manuales', 'Eléctricas', 'Construcción', 'Plomería', 'Electricidad', 'Pintura', 'Fijaciones', 'Jardinería', 'Seguridad', 'Varios'];
    
    // Mapeo de categorías a iconos de Lucide
    const CATEGORY_ICONS = {
        'Todas': 'list-checks',
        'Manuales': 'wrench',
        'Eléctricas': 'power',
        'Construcción': 'brick-wall',
        'Plomería': 'droplet',
        'Electricidad': 'zap',
        'Pintura': 'paintbrush',
        'Fijaciones': 'crosshair',
        'Jardinería': 'shovel',
        'Seguridad': 'shield-check',
        'Varios': 'box',
    };

    // 25 Productos iniciales
    const DATOS_INICIALES = [
        // Productos existentes
        { id: 1715001, name: 'Martillo Carpintero 16oz', category: 'Manuales', price: 15.50, quantity: 45, minStock: 10, sku: 'HM-001', location: 'A-1' },
        { id: 1715002, name: 'Taladro Percutor 750W', category: 'Eléctricas', price: 85.00, quantity: 8, minStock: 5, sku: 'HE-102', location: 'Vitrina' },
        { id: 1715003, name: 'Cemento Portland 50kg', category: 'Construcción', price: 9.50, quantity: 200, minStock: 50, sku: 'CO-500', location: 'Bodega' },
        { id: 1715004, name: 'Tubo PVC 1/2" (3m)', category: 'Plomería', price: 4.20, quantity: 12, minStock: 30, sku: 'PL-020', location: 'P-1' },
        { id: 1715005, name: 'Bombilla LED 10W', category: 'Electricidad', price: 3.50, quantity: 5, minStock: 20, sku: 'EL-055', location: 'E-3' },
        // Productos Nuevos (20)
        { id: 1715006, name: 'Llave Ajustable 12"', category: 'Manuales', price: 18.99, quantity: 30, minStock: 8, sku: 'HM-010', location: 'A-2' },
        { id: 1715007, name: 'Sierra Circular 1400W', category: 'Eléctricas', price: 120.00, quantity: 6, minStock: 4, sku: 'HE-110', location: 'Vitrina' },
        { id: 1715008, name: 'Ladrillo Hueco 8x18x33', category: 'Construcción', price: 0.85, quantity: 800, minStock: 100, sku: 'CO-505', location: 'Patio' },
        { id: 1715009, name: 'Grifo Monomando Cocina', category: 'Plomería', price: 55.00, quantity: 15, minStock: 5, sku: 'PL-030', location: 'P-2' },
        { id: 1715010, name: 'Cable THHN 12 AWG (100m)', category: 'Electricidad', price: 75.00, quantity: 10, minStock: 5, sku: 'EL-060', location: 'E-4' },
        { id: 1715011, name: 'Brocha 3 Pulgadas', category: 'Pintura', price: 4.50, quantity: 50, minStock: 15, sku: 'PT-200', location: 'Pint' },
        { id: 1715012, name: 'Tornillo Autoperforante #8 (100u)', category: 'Fijaciones', price: 6.20, quantity: 150, minStock: 30, sku: 'FJ-005', location: 'Caja-1' },
        { id: 1715013, name: 'Guantes de Trabajo Reforzados', category: 'Seguridad', price: 11.00, quantity: 40, minStock: 10, sku: 'SG-001', location: 'Seg' },
        { id: 1715014, name: 'Escalera Plegable 5 Pasos', category: 'Varios', price: 45.00, quantity: 7, minStock: 3, sku: 'VR-100', location: 'Alto' },
        { id: 1715015, name: 'Tijeras de Podar Ergonómicas', category: 'Jardinería', price: 22.50, quantity: 25, minStock: 5, sku: 'JR-001', location: 'Jar-1' },
        { id: 1715016, name: 'Candado de Seguridad 50mm', category: 'Seguridad', price: 9.80, quantity: 35, minStock: 10, sku: 'SG-005', location: 'Seg' },
        { id: 1715017, name: 'Masilla Acrílica Blanca (1kg)', category: 'Pintura', price: 7.50, quantity: 60, minStock: 20, sku: 'PT-210', location: 'Pint' },
        { id: 1715018, name: 'Disco de Corte Metal 4.5"', category: 'Eléctricas', price: 3.10, quantity: 100, minStock: 40, sku: 'HE-120', location: 'HE-Acc' },
        { id: 1715019, name: 'Nivel Burbuja 60cm', category: 'Manuales', price: 25.90, quantity: 18, minStock: 5, sku: 'HM-015', location: 'A-3' },
        { id: 1715020, name: 'Manguera de Jardín 15m', category: 'Jardinería', price: 35.00, quantity: 12, minStock: 6, sku: 'JR-005', location: 'Jar-2' },
        { id: 1715021, name: 'Adhesivo de Contacto 1L', category: 'Varios', price: 14.75, quantity: 28, minStock: 7, sku: 'VR-110', location: 'Alto' },
        { id: 1715022, name: 'Clavo Punta París 2" (1kg)', category: 'Fijaciones', price: 5.50, quantity: 80, minStock: 20, sku: 'FJ-010', location: 'Caja-2' },
        { id: 1715023, name: 'Sensor de Movimiento', category: 'Electricidad', price: 19.99, quantity: 10, minStock: 5, sku: 'EL-070', location: 'E-5' },
        { id: 1715024, name: 'Sellador de Silicona Transparente', category: 'Construcción', price: 6.80, quantity: 40, minStock: 10, sku: 'CO-510', location: 'Bodega' },
        { id: 1715025, name: 'Bomba Sumergible 1/2 HP', category: 'Plomería', price: 150.00, quantity: 4, minStock: 2, sku: 'PL-040', location: 'P-3' },
    ];

    // --- 2. SISTEMA DE GESTIÓN (Lógica de la Aplicación) ---
    const App = {
        data: {
            inventory: [],
            sales: [],
            cart: [], // Carrito de compras
            filter: { term: '', category: 'Todas' },
            tab: 'inventory', // 'inventory', 'cart', 'sales'
            modal: { open: false, type: null, item: null }
        },

        init() {
            // Cargar datos de localStorage para persistencia (simulando una DB)
            const savedInv = localStorage.getItem('coso_inv_v4'); 
            const savedSales = localStorage.getItem('coso_sales_v4');
            const savedCart = localStorage.getItem('coso_cart_v4');

            if (savedInv) {
                this.data.inventory = JSON.parse(savedInv);
            } else {
                this.data.inventory = DATOS_INICIALES;
                this.save();
            }

            if (savedSales) this.data.sales = JSON.parse(savedSales);
            if (savedCart) this.data.cart = JSON.parse(savedCart);

            this.render();
        },

        save() {
            // Guardar datos en localStorage
            localStorage.setItem('coso_inv_v4', JSON.stringify(this.data.inventory));
            localStorage.setItem('coso_sales_v4', JSON.stringify(this.data.sales));
            localStorage.setItem('coso_cart_v4', JSON.stringify(this.data.cart));
            this.render();
        },

        // --- Acciones de Navegación y Filtros ---
        setTab(tabName) {
            this.data.tab = tabName;
            this.render();
        },

        updateSearch(val) {
            this.data.filter.term = val;
            this.render();
            // Mantener el foco en el campo de búsqueda después de renderizar
            setTimeout(() => {
                const input = document.getElementById('search-input');
                if(input) {
                    input.focus();
                    input.setSelectionRange(val.length, val.length);
                }
            }, 0);
        },

        updateCategory(val) {
            this.data.filter.category = val;
            this.data.filter.term = ''; // Limpiar búsqueda de texto al cambiar la categoría
            this.render();
        },

        openModal(type, id = null) {
            const item = id ? this.data.inventory.find(i => i.id === id) : null;
            this.data.modal = { open: true, type, item };
            this.render();
        },

        closeModal() {
            this.data.modal = { open: false, type: null, item: null };
            this.render();
        },

        // --- Lógica del Negocio (Carrito y Ventas) ---

        // Agregar al Carrito
        addToCart(qty) {
            const item = this.data.modal.item;
            
            // Validar stock disponible
            const existingInCart = this.data.cart.find(c => c.id === item.id);
            const currentCartQty = existingInCart ? existingInCart.qty : 0;
            
            if (qty + currentCartQty > item.quantity) {
                Swal.fire('Stock Insuficiente', `Solo tienes ${item.quantity} disponibles y ya tienes ${currentCartQty} en el carrito.`, 'warning');
                return;
            }

            if (existingInCart) {
                existingInCart.qty += qty;
                existingInCart.total = existingInCart.qty * existingInCart.price;
            } else {
                this.data.cart.push({
                    id: item.id,
                    name: item.name,
                    qty: qty,
                    price: item.price,
                    total: qty * item.price,
                    sku: item.sku
                });
            }

            this.save();
            this.closeModal();
            const Toast = Swal.mixin({ toast: true, position: 'top-end', showConfirmButton: false, timer: 1500 });
            Toast.fire({ icon: 'success', title: 'Agregado al Carrito' });
        },

        // Eliminar del Carrito
        removeFromCart(index) {
            this.data.cart.splice(index, 1);
            this.save();
        },

        // PROCESAR VENTA FINAL (Checkout con cálculo de vuelto)
        checkout() {
            if (this.data.cart.length === 0) return;

            const total = this.calculateCartTotal();

            // PASO 1: Solicitar dinero recibido
            Swal.fire({
                title: 'Total a Cobrar',
                text: `El total de la venta es: $${total.toFixed(2)}`,
                input: 'number',
                inputLabel: 'Dinero Recibido del Cliente ($)',
                inputValue: total.toFixed(2), 
                confirmButtonText: 'Calcular Vuelto',
                showCancelButton: true,
                cancelButtonText: 'Cancelar Venta',
                inputValidator: (value) => {
                    if (!value || parseFloat(value) < total) {
                        return 'El monto recibido debe ser mayor o igual al total ($' + total.toFixed(2) + ')';
                    }
                },
                confirmButtonColor: '#008080',
            }).then((cashResult) => {
                if (cashResult.isConfirmed) {
                    const cashReceived = parseFloat(cashResult.value);
                    const change = cashReceived - total;

                    // PASO 2: Mostrar vuelto y confirmar venta final
                    Swal.fire({
                        title: 'Vuelto a Entregar',
                        html: `
                            <p class="text-xl font-bold text-slate-700 mb-2">Total: $${total.toFixed(2)}</p>
                            <p class="text-xl font-bold text-slate-700 mb-4">Recibido: $${cashReceived.toFixed(2)}</p>
                            <div class="p-3 bg-teal-100 rounded-lg text-teal-800 text-2xl font-extrabold shadow-inner">
                                VUELTO: $${change.toFixed(2)}
                            </div>
                        `,
                        icon: 'question',
                        showCancelButton: true,
                        confirmButtonColor: '#22c55e', 
                        confirmButtonText: 'Confirmar Venta y Registrar',
                        cancelButtonText: 'Revisar Monto'
                    }).then((finalResult) => {
                        if (finalResult.isConfirmed) {
                            // PASO 3: Finalizar la venta, restar stock y registrar egresos
                            const timestamp = new Date().toLocaleString();
                            
                            this.data.cart.forEach(cartItem => {
                                // 1. Restar del Inventario Real
                                const inventoryItem = this.data.inventory.find(i => i.id === cartItem.id);
                                if (inventoryItem) {
                                    inventoryItem.quantity -= cartItem.qty;
                                }

                                // 2. Agregar a Historial de Egresos
                                this.data.sales.unshift({
                                    id: Date.now() + Math.random(), 
                                    itemName: cartItem.name,
                                    qty: cartItem.qty,
                                    price: cartItem.price,
                                    total: cartItem.total,
                                    date: timestamp
                                });
                            });

                            // Limpiar carrito
                            this.data.cart = [];
                            this.save();
                            this.setTab('sales'); // Ir a historial

                            Swal.fire('¡Venta Completada!', `Vuelto entregado: $${change.toFixed(2)}`, 'success');
                        }
                    });
                }
            });
        },

        // Guardar/Editar Producto
        saveItem(formData) {
            const newItem = {
                id: this.data.modal.item ? this.data.modal.item.id : Date.now(),
                name: formData.get('name'),
                sku: formData.get('sku'),
                category: formData.get('category'),
                price: parseFloat(formData.get('price')),
                quantity: parseInt(formData.get('quantity')),
                minStock: parseInt(formData.get('minStock')),
                location: formData.get('location')
            };

            if (this.data.modal.item) {
                const idx = this.data.inventory.findIndex(i => i.id === newItem.id);
                this.data.inventory[idx] = newItem;
                Swal.fire({ icon: 'success', title: 'Actualizado', timer: 1000, showConfirmButton: false });
            } else {
                this.data.inventory.push(newItem);
                Swal.fire({ icon: 'success', title: 'Creado', timer: 1000, showConfirmButton: false });
            }
            this.save();
            this.closeModal();
        },

        // Eliminar Producto
        deleteItem(id) {
            Swal.fire({
                title: '¿Borrar?',
                text: "No podrás deshacer esto.",
                icon: 'warning',
                showCancelButton: true,
                confirmButtonColor: '#d33',
                confirmButtonText: 'Eliminar'
            }).then((result) => {
                if (result.isConfirmed) {
                    this.data.inventory = this.data.inventory.filter(i => i.id !== id);
                    this.save();
                    Swal.fire('Eliminado', '', 'success');
                }
            })
        },

        // --- Helpers ---
        calculateCartTotal() {
            return this.data.cart.reduce((acc, item) => acc + item.total, 0);
        },

        getFilteredInventory() {
            return this.data.inventory.filter(item => {
                const term = this.data.filter.term.toLowerCase();
                const matchName = item.name.toLowerCase().includes(term) || item.sku.toLowerCase().includes(term);
                const matchCat = this.data.filter.category === 'Todas' || item.category === this.data.filter.category;
                return matchName && matchCat;
            });
        },

        getStockStatus(qty, min) {
            if (qty === 0) return { color: 'bg-red-100 text-red-700 border border-red-200', text: 'AGOTADO' };
            if (qty <= min) return { color: 'bg-orange-100 text-orange-700 border border-orange-200', text: 'CRÍTICO' };
            return { color: 'bg-green-100 text-green-700 border border-green-200', text: 'NORMAL' };
        },

        // --- RENDERIZADO PRINCIPAL ---
        render() {
            const root = document.getElementById('root');
            const items = this.getFilteredInventory();
            
            // Icono de logo SVG
            const logoIcon = `
            <svg width="32" height="32" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
                <path d="M50 0 L100 20 L100 80 L50 100 L0 80 L0 20 Z" fill="#008080"/>
                <path d="M50 10 L90 25 L90 75 L50 90 L10 75 L10 25 Z" stroke="#A79532" stroke-width="6" fill="none"/>
                <g transform="translate(10 0) scale(0.7) rotate(10 50 50)">
                    <rect x="55" y="40" width="35" height="15" rx="5" fill="white" transform="rotate(20 55 40)"/>
                    <rect x="25" y="45" width="40" height="10" rx="3" fill="white" transform="rotate(-30 25 45)"/>
                </g>
            </svg>`;

            const cartCount = this.data.cart.reduce((acc, item) => acc + item.qty, 0);
            
            let html = `
            <div class="max-w-7xl mx-auto">
                
                <!-- HEADER (Barra de navegación superior) -->
                <header class="bg-teal-coso text-white sticky top-0 z-40 shadow-md">
                    <div class="px-4 py-3 md:py-4">
                        <div class="flex flex-col gap-3">
                            <div class="flex justify-between items-center">
                                <!-- Logo y Título -->
                                <div class="flex items-center gap-3">
                                    <div class="p-1 bg-white/10 rounded-lg border border-gold-coso/50 shadow-sm backdrop-blur-sm">${logoIcon}</div>
                                    <div><h1 class="text-xl font-bold leading-tight">Ferretería El Coso</h1><div class="text-xs text-teal-100/80">Gestión Inteligente</div></div>
                                </div>
                                <!-- Botón Nuevo Producto -->
                                <button onclick="App.openModal('edit')" class="bg-emerald-500 hover:bg-emerald-600 px-3 py-2 rounded-lg font-medium shadow-md fl
