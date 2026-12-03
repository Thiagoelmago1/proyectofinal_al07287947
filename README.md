# proyectofinal_al07287947
torneofutbol

  PROYECTO FINAL: SISTEMA CRUD CON TKINTER
# Nombre del sistema:
# Integrantes:

import tkinter as tk
from tkinter import ttk
from tkinter import messagebox
from tkinter import scrolledtext
import os

# ============================================================
#  CONFIGURACIÓN (Día 1)
# ============================================================
NOMBRE_SISTEMA = "Torneo de Futbal"
INTEGRANTES = "Alejandro Urzais Álvaro Díaz (AL07293822) · Mauricio Gael de León Salazar (AL05255077)· Santiago Muñoz (AL07287947)"

FONDO = "white"
FONDO_GRIS = "#151010"
COLOR_TEXTO = "#A40B0B"
COLOR_BOTON = "#A71010"
COLOR_BOTON_MOUSE = "#132B8A"
COLOR_TEXTO_BOTON = "white"
COLOR_TITULOS = "#B10505"

LETRA_TITULO = ("Trebuchet MS", 26, "bold")
LETRA_SUBTITULO = ("Trebuchet MS", 15, "bold")
LETRA_BOTON = ("Trebuchet MS", 13, "bold")
LETRA_NORMAL = ("Verdana", 11)

# Logo: archivo logo.png de 90 x 90 pixeles en la misma carpeta que este programa
ARCHIVO_LOGO = "logo.png.png"


# ============================================================
#  DATOS (Día 1)
#  Cada registro: [clave, nombre, categoría, precio, cantidad]
# ============================================================
CLAVE = 0
NOMBRE = 1
CATEGORIA = 2
PRECIO = 3
CANTIDAD = 4

PREFIJO_CLAVE = "PER"

registros = [
    
    ["TEA001", "Chivas", "Guadalajara", 400, 18],
    ["TEA002", "Tigres", "Monterrey", 400, 18],
    ["TEA003", "Rayados", "Monterrey", 400, 18],
    ["TEA004", "Pumas", "CDMX", 400, 18],
    ["TEA005", "America", "CDMX", 400, 18],
    ["TEA006", "Atlas", "Guadalajara", 400, 18],
    ["TEA007", "Necaxa", "Aguascalientes", 400, 18],
    ["TEA008", "Pachuca", "Hidalgo", 400, 18],
    ["TEA009", "Puebla", "Puebla", 400, 18],
    ["TEA010", "Queretaro", "QUERETARO", 400, 18],
]


# ============================================================
#  FUNCIONES DE APOYO (ya están listas)
# ============================================================

def mostrar(texto):
    area_resultados.config(state="normal")
    area_resultados.delete("1.0", tk.END)
    area_resultados.insert(tk.END, texto)
    area_resultados.config(state="disabled")


def generar_clave():
    numero_mayor = 0
    for registro in registros:
        numero = int(registro[CLAVE][len(PREFIJO_CLAVE):])
        if numero > numero_mayor:
            numero_mayor = numero
    return PREFIJO_CLAVE + str(numero_mayor + 1).zfill(3)


def buscar_posicion(clave_buscada):
    for posicion in range(len(registros)):
        if registros[posicion][CLAVE] == clave_buscada.upper():
            return posicion
    return -1


def etiqueta(contenedor, texto, fila):
    tk.Label(contenedor, text=texto, font=LETRA_NORMAL, bg=FONDO_GRIS, fg=COLOR_TEXTO).grid(row=fila, column=0, sticky="e", pady=4)


def caja_texto(contenedor, fila, ancho=25):
    caja = tk.Entry(contenedor, font=LETRA_NORMAL, width=ancho, bg="white", fg=COLOR_TEXTO,
                    insertbackground=COLOR_TEXTO, relief="solid", bd=1)
    caja.grid(row=fila, column=1, pady=4, padx=(6, 0))
    return caja


def boton(contenedor, texto, funcion, fila, columna):
    ttk.Button(contenedor, text=texto, style="Sistema.TButton", command=funcion).grid(row=fila, column=columna, pady=12, padx=6)


def nueva_ventanita(titulo):
    ventanita = tk.Toplevel(ventana)
    ventanita.title(titulo)
    ventanita.config(bg=FONDO_GRIS, padx=20, pady=20)
    ventanita.resizable(False, False)
    ventanita.grab_set()
    tk.Label(ventanita, text=titulo, font=LETRA_SUBTITULO, bg=FONDO_GRIS, fg=COLOR_TITULOS).grid(row=0, column=0, columnspan=2, pady=(0, 12))
    return ventanita


# ============================================================
#  REGLAS DEL SISTEMA
# ============================================================

def es_numero_valido(texto):
    # Día 2: RS02
    #isdigit() revisar que el texto que pone el usuario sean numeros
    if texto.isdigit() and int(texto) > 0:
        return True
    return False


def texto_alerta(cantidad):
    # Día 1: RS08 
    if cantidad ==0:
        return "El producto esta agotado"
    #Este mensaje es de alert que quedan 3 o menos productos
    if cantidad > 18 and cantidad <=500:
        return "Por qué tu equipo tiene mas de 18 jugadores"
    return ""


def cumple_regla_propia(registro):
    # Día 3: RS10
    if registro[CATEGORIA] == "Reseñas" and registro[CANTIDAD] >5:
        return True 
    return False


# ============================================================
#  BIENVENIDA
# ============================================================

def bienvenida():
    area_resultados.config(state="normal")
    area_resultados.delete("1.0", tk.END)
    area_resultados.tag_configure("titulo", font=("Trebuchet MS", 24, "bold"), foreground=COLOR_TITULOS, justify="center")
    area_resultados.tag_configure("centro", font=LETRA_NORMAL, foreground=COLOR_TEXTO, justify="center")
    area_resultados.insert(tk.END, "\nBienvenidos a " + NOMBRE_SISTEMA + "\n\n", "titulo")
    area_resultados.insert(tk.END, "Usa el menú de la izquierda para administrar los registros.\n", "centro")
    area_resultados.config(state="disabled")


# ============================================================
#  IMPRIMIR (Día 1)
# ============================================================

def imprimir():
    # Día 1: RS07 y RS08
    mostrar("Día 1: aquí se muestra la tabla de registros.")
    #Este es el botón de Inventario

    if len(registros) == 0:
        mostrar("No hay registros")
    else:
        texto = "CLAVE\tNombre\tCategoria\tPrecio\tCantidad\tAlerta\n"
        #Aquiempezamos el forpara hacer el recorrido de todas las filas de los 10 productos que di de alta
        for registro in registros: 
            texto = texto + registro[CLAVE] + "\t"
            texto = texto + registro[NOMBRE] + "\t"
            texto = texto + registro[CATEGORIA] + "\t"
            texto = texto + "$" + str(registro[PRECIO]) + "\t" # Convierte el precio que es un numero en texto para poder ponerlo aqui
            texto = texto + str(registro[CANTIDAD]) + "\t" # Convierte CANTIDAD que es numero a texto para poder ponerlo aqui tmb
            texto = texto + texto_alerta(registro[CANTIDAD]) + "\t" + "\n" #Aqui pongo el mensaje de alerta del producto y brinco renglon
        #Al final de la tabla voy aponer el Total de registros o productos que tengo y di de alta, que eran 10
        texto = texto + "\nTotal de equipos registrados: " + str(len(registros))
        mostrar(texto)

# ============================================================
#  ALTAS (Día 2)
# ============================================================

def abrir_altas():
    ventanita = nueva_ventanita("Altas")

    clave_nueva = generar_clave()
    etiqueta(ventanita, "Clave:", 1)
    tk.Label(ventanita, text=clave_nueva, font=LETRA_NORMAL, bg=FONDO_GRIS, fg=COLOR_TEXTO).grid(row=1, column=1, sticky="w", pady=4, padx=(6, 0))

    etiqueta(ventanita, "Nombre:", 2)
    caja_nombre = caja_texto(ventanita, 2)

    etiqueta(ventanita, "Categoria:", 3)
    caja_categoria = caja_texto(ventanita, 3)

    etiqueta(ventanita, "Precio:", 4)
    caja_precio = caja_texto(ventanita, 4)

    etiqueta(ventanita, "Cantidad:", 5)
    caja_cantidad = caja_texto(ventanita, 5)
    

    def guardar():
        # Día 2: RS01, RS02 y RS03
        mostrar("Día 2: aquí se guarda el registro.")
        nombre = caja_nombre.get().strip()
        categoria = caja_categoria.get().strip() 
        precio = caja_precio.get().strip()
        cantidad = caja_cantidad.get().strip()

        #tenemos que llenar todos los campos sí o sí, no puede dejar de llenar nada
        if nombre == "" or categoria == "" or precio == "" or cantidad == "":
            messagebox.showerror("Error", "Oye me debes llenar todos los campos", parent=ventanita)
        # que requirimiento es?
        elif not es_numero_valido(precio):
            messagebox.showerror("Error", "Cantidad mayor a cero", parent=ventanita)
        #Que requirimiento es?
        elif messagebox.askyesno("Confirmar", "Querés guardar" + clave_nueva + "?", parent=ventanita):
           registros.append([clave_nueva, nombre, categoria, int(precio), int(cantidad)])              
           ventanita.destroy() 
           imprimir()
    boton(ventanita, "Guardar", guardar, 10, 0)
    boton(ventanita, "Cancelar", ventanita.destroy, 10, 1)

# ============================================================
#  CONSULTAS (Día 2)
# ============================================================

def abrir_consultas():
    ventanita = nueva_ventanita("Consultas")

    etiqueta(ventanita, "Buscar:", 1)
    caja_busqueda = caja_texto(ventanita, 1)

    def buscar():
        busqueda = caja_busqueda.get().strip().lower()

        texto = "Clave\tNombre\tCategoría\tPrecio\tCantidad\tAlerta\n"
        encontrados = 0

        for registro in registros:
            if (
                busqueda in str(registro[CLAVE]).lower()
                or busqueda in str(registro[NOMBRE]).lower()
                or busqueda in str(registro[CATEGORIA]).lower()
            ):
                texto += str(registro[CLAVE]) + "\t"
                texto += str(registro[NOMBRE]) + "\t"
                texto += str(registro[CATEGORIA]) + "\t"
                texto += str(registro[PRECIO]) + "\t"
                texto += str(registro[CANTIDAD]) + "\t"
                texto += texto_alerta(registro[CANTIDAD]) + "\n"

                encontrados += 1

        if encontrados == 0:
            mostrar("No hay resultados, intenta buscar otra cosa.")
        else:
            mostrar(
                texto + "\nRegistros encontrados: "
                + str(encontrados)
            )

    boton(ventanita, "Buscar", buscar, 2, 0)
    boton(ventanita, "Cancelar", ventanita.destroy, 2, 1)
# ============================================================
#  BAJAS (Día 3)
# ============================================================

def abrir_bajas():
    ventanita = nueva_ventanita("Bajas")

    etiqueta(ventanita, "Clave:", 1)
    caja_clave = caja_texto(ventanita, 1, 20)

    def eliminar():
        clave = caja_clave.get().strip()
        posicion = buscar_posicion(clave)

        if posicion == -1:
            messagebox.showerror(
                "Error",
                "Ese registro no existe, busca otro",
                parent=ventanita
            )

        elif messagebox.askyesno(
            "Confirmar",
            "¿Confirmas que quieres eliminar " + registros[posicion][NOMBRE] + "?",
            parent=ventanita
        ):
            registros.pop(posicion)
            ventanita.destroy()
            imprimir()

        else:
            messagebox.showinfo(
                "Cancelado",
                "Baja cancelada",
                parent=ventanita
            )

    boton(ventanita, "Eliminar", eliminar, 2, 0)
    boton(ventanita, "Cancelar", ventanita.destroy, 2, 1)


# ============================================================
#  CAMBIOS (Día 3)
# ============================================================

def abrir_cambios():
    ventanita = nueva_ventanita("Cambios")

    etiqueta(ventanita, "Clave:", 1)
    caja_clave = caja_texto(ventanita, 1, 20)

    def modificar():
        clave = caja_clave.get().strip()
        posicion = buscar_posicion(clave)

        if posicion == -1:
            messagebox.showerror("Error","Ese registro no existe, busca otro",parent=ventanita   )
        else:
            registro = registros[posicion]

            ventana_cambios = nueva_ventanita("Modificar registro")

            etiqueta(ventana_cambios, "Nombre:", 1)
            caja_nombre = caja_texto(ventana_cambios, 1, 20)
            caja_nombre.insert(0, registro[NOMBRE])

            etiqueta(ventana_cambios, "Categoria:", 2)
            caja_categoria = caja_texto(ventana_cambios, 2, 20)
            caja_categoria.insert(0, registro[CATEGORIA])

            etiqueta(ventana_cambios, "Precio:", 3)
            caja_precio = caja_texto(ventana_cambios, 3, 20)
            caja_precio.insert(0, str(registro[PRECIO]))

            etiqueta(ventana_cambios, "Cantidad:", 4)
            caja_cantidad = caja_texto(ventana_cambios, 4, 20)
            caja_cantidad.insert(0, str(registro[CANTIDAD]))

            def guardar():
                nombre = caja_nombre.get().strip()
                categoria = caja_categoria.get().strip()
                precio = caja_precio.get().strip()
                cantidad = caja_cantidad.get().strip()

                if nombre == "" or categoria == "" or precio == "" or cantidad == "":
                    messagebox.showerror(
                        "Error",
                        "Debes llenar todos los campos",
                        parent=ventana_cambios
                    )

                elif not precio.isdigit() or int(precio) <= 0:
                    messagebox.showerror(
                        "Error",
                        "El precio debe ser un número mayor a cero",
                        parent=ventana_cambios
                    )

                elif not cantidad.isdigit() or int(cantidad) < 0:
                    messagebox.showerror(
                        "Error",
                        "La cantidad debe ser un número válido",
                        parent=ventana_cambios
                    )

                elif messagebox.askyesno(
                    "Confirmar",
                    "¿Deseas guardar los cambios?",
                    parent=ventana_cambios
                ):
                    registros[posicion] = [
                        registro[CLAVE],
                        nombre,
                        categoria,
                        int(precio),
                        int(cantidad)
                    ]

                    messagebox.showinfo(
                        "Éxito",
                        "Registro modificado correctamente",
                        parent=ventana_cambios
                    )

                    ventana_cambios.destroy()
                    ventanita.destroy()
                    imprimir()

            boton(
                ventana_cambios,
                "Guardar cambios",
                guardar,
                5,
                0
            )

            boton(
                ventana_cambios,
                "Cancelar",
                ventana_cambios.destroy,
                5,
                1
            )

    boton(ventanita, "Buscar y modificar", modificar, 2, 0)
    boton(ventanita, "Cancelar", ventanita.destroy, 2, 1)


# ============================================================
#  SALIR (Día 3)
# ============================================================

def salir():
    # Día 3: RS09
    if messagebox.askyesno("Salir", "Super seguro que quieres salir del sistema?"):
        ventana.destroy()
# ============================================================
#  VENTANA PRINCIPAL (ya está lista)
# ============================================================

ventana = tk.Tk()
ventana.title(NOMBRE_SISTEMA)
ventana.geometry("1100x650")
ventana.config(bg=FONDO)

estilo = ttk.Style()
estilo.theme_use("clam")
estilo.configure("Sistema.TButton", font=LETRA_BOTON, background=COLOR_BOTON, foreground=COLOR_TEXTO_BOTON,
                 borderwidth=0, focuscolor=COLOR_BOTON, padding=(16, 8))
estilo.map("Sistema.TButton", background=[("active", COLOR_BOTON_MOUSE)])

encabezado = tk.Frame(ventana, bg=FONDO)
encabezado.pack(pady=15)

if os.path.exists(ARCHIVO_LOGO):
    imagen_logo = tk.PhotoImage(file=ARCHIVO_LOGO)
    ventana.iconphoto(False, imagen_logo)
    tk.Label(encabezado, image=imagen_logo, bg=FONDO).pack(side="left", padx=10)

tk.Label(encabezado, text=NOMBRE_SISTEMA, font=LETRA_TITULO, bg=FONDO, fg=COLOR_TITULOS).pack(side="left")

cuerpo = tk.Frame(ventana, bg=FONDO)
cuerpo.pack(fill="both", expand=True, padx=20)

menu = tk.Frame(cuerpo, bg=FONDO_GRIS, padx=15, pady=15)
menu.pack(side="left", fill="y")
tk.Label(menu, text="MENÚ", font=LETRA_SUBTITULO, bg=FONDO_GRIS, fg=COLOR_TITULOS).pack(pady=(0, 10))

botones = [
    ("Altas", abrir_altas),
    ("Bajas", abrir_bajas),
    ("Cambios", abrir_cambios),
    ("Consultas", abrir_consultas),
    ("Imprimir", imprimir),
    ("Salir", salir),
]
for texto_boton, funcion in botones:
    ttk.Button(menu, text=texto_boton, style="Sistema.TButton", width=12, command=funcion).pack(pady=6)

area_resultados = scrolledtext.ScrolledText(cuerpo, font=LETRA_NORMAL, bg=FONDO, fg=COLOR_TEXTO, wrap="none",
                                            tabs=(80, 290, 400, 480, 550, 680), padx=10, pady=10)
area_resultados.pack(side="left", fill="both", expand=True, padx=(15, 0))

tk.Label(ventana, text=INTEGRANTES, font=("Verdana", 10), bg=FONDO, fg="gray").pack(pady=10)

bienvenida()
ventana.mainloop()
