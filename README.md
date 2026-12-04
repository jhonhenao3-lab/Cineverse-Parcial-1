Proyecto - introducción a JetpackCompose - Primer Corte
1. Objetivo de la actividad
Desarrollar una primera versión funcional de una aplicación móvil para el negocio
asignado a cada estudiante al inicio del curso.
El propósito es aplicar los conocimientos adquiridos en las primeras sesiones:
componentes de Jetpack Compose, organización de interfaces, listas,
componentes reutilizables, manejo de estado y eventos, personalización con
Material 3 y navegación entre pantallas.
La aplicación debe tener una identidad propia y ofrecer funcionalidades
relacionadas con las necesidades del negocio seleccionado.
2. Requisitos de la aplicación
A. Diseño e identidad visual
La aplicación debe contar con una interfaz personalizada y coherente con el
negocio.
Se requiere:
● Nombre e identidad visual del negocio.
● Paleta de colores personalizada mediante Material 3.
● Configuración del tema utilizando Color.kt, Theme.kt y Type.kt.
● Uso adecuado de tipografías, imágenes, espaciados y componentes
visuales.
● Interfaz organizada, legible y visualmente consistente.
Importante: no se trata únicamente de cambiar el nombre y los colores de
ElectroStore. El diseño debe adaptarse al contexto de cada negocio.

B. Navegación entre pantallas
La aplicación debe contar con mínimo tres pantallas diferentes y funcionales,
implementadas mediante Navigation Compose.
Las pantallas deben tener propósitos definidos y permitir al usuario desplazarse
entre ellas.
Algunos ejemplos:
● Restaurante: Inicio, Menú y Mi pedido.
● Tienda: Inicio, Catálogo y Carrito.
● Gimnasio: Inicio, Planes y Mis actividades.
● Librería: Inicio, Catálogo y Favoritos.
● Servicios: Inicio, Servicios y Mis solicitudes.
Se debe utilizar NavController y NavHost para gestionar la navegación.
C. Componentes y organización
La aplicación debe utilizar los componentes y conceptos vistos en clase:
● Layouts como Column, Row y Box.
● Modificadores para tamaños, espacios y distribución.
● Componentes Material 3 como Card, Button, Text, OutlinedTextField, entre
otros.
● Al menos una lista dinámica utilizando LazyColumn o LazyRow.
● Una data class para representar la información principal del negocio.
● Una colección con mínimo seis elementos relacionados con el negocio.
● Mínimo dos componentes @Composable reutilizables.
Los elementos de las listas deben generarse a partir de colecciones de datos y no
mediante tarjetas escritas manualmente una por una.
D. Funcionalidades interactivas
La aplicación debe implementar mínimo tres funcionalidades interactivas
reales, utilizando estado y eventos de Jetpack Compose.
Se aplicará la siguiente condición:
Una (1) funcionalidad puede ser una de las desarrolladas durante las clases.
Las otras dos (2) deben ser funcionalidades nuevas, propuestas e
implementadas por el estudiante y adaptadas a su negocio.
Entre las funcionalidades trabajadas en clase se encuentran:

● Búsqueda y filtrado de productos.
● Agregar y quitar elementos de un carrito.
● Aumentar y disminuir cantidades.
● Mostrar las cantidades seleccionadas en otra pantalla.
Los estudiantes pueden reutilizar una de estas funcionalidades como parte de su
proyecto, pero deberán desarrollar otras dos que aporten valor a la aplicación.
Ejemplos de funcionalidades nuevas:
● Filtrar elementos por categorías seleccionables.
● Ordenar productos o servicios por precio, nombre o calificación.
● Marcar y desmarcar elementos favoritos y consultarlos en otra pantalla.
● Calcular automáticamente el valor total de un pedido.
● Aplicar descuentos según condiciones definidas.
● Crear un formulario con validaciones y mostrar un resumen de la
información ingresada.
● Seleccionar una fecha, horario o turno y mostrar la selección.
● Comparar productos, planes o servicios.
● Configurar opciones de un producto o servicio y actualizar su resumen.
Estos son ejemplos, no una lista cerrada. Cada estudiante puede proponer
funcionalidades diferentes siempre que sean coherentes con su negocio.
Condiciones importantes:
● Las tres funcionalidades deben realizar acciones reales y producir cambios
visibles en la aplicación.
● No se considerarán funcionalidades los botones que no hacen nada o las
pantallas que únicamente muestran información estática.
● Las dos funcionalidades nuevas deben ser diferentes entre sí y representar
comportamientos distintos, no simples variaciones visuales de la misma
acción.
● Se valorará que las funcionalidades respondan a necesidades reales del
negocio.
● No es obligatorio implementar un carrito si no tiene sentido para el tipo de
aplicación.
3. Alcance del proyecto
Para este primer corte no es necesario implementar:
● Bases de datos.
● Conexión a API.
● Autenticación real.
● Persistencia de información.

● Arquitectura MVVM.
● Uso de ViewModel.
Se pueden utilizar datos locales definidos directamente en el proyecto.
Lo importante es demostrar el manejo de interfaces, componentes, navegación,
estado y eventos.

package com.example.cinescreen

import android.os.Bundle
import android.widget.Toast
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.annotation.DrawableRes
import androidx.compose.foundation.Image
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.res.painterResource
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

// ==========================================
// 1. MODELO DE DATOS
// ==========================================
data class Movie(
    val id: Int,
    val title: String,
    val genre: String,
    val rating: String,
    val duration: String,
    val pricePerTicket: Double,
    @DrawableRes val imageRes: Int
)

// ==========================================
// 2. COLECCIÓN DE DATOS (REPOSITORIO)
// ==========================================
object MovieRepository {
    val movieList = listOf(
        Movie(
            id = 1,
            title = "Inception",
            genre = "Ciencia Ficción",
            rating = "4.8",
            duration = "2h 28m",
            pricePerTicket = 12000.0,
            imageRes = R.drawable.poster_inception // Asegúrate de tener esta imagen en res/drawable
        ),
        Movie(
            id = 2,
            title = "Spider-Man: Across the Spider-Verse",
            genre = "Animación / Acción",
            rating = "4.9",
            duration = "2h 20m",
            pricePerTicket = 14000.0,
            imageRes = R.drawable.poster_spiderman
        ),
        Movie(
            id = 3,
            title = "Oppenheimer",
            genre = "Biografía / Drama",
            rating = "4.7",
            duration = "3h 00m",
            pricePerTicket = 15000.0,
            imageRes = R.drawable.poster_oppenheimer
        ),
        Movie(
            id = 4,
            title = "Interstellar",
            genre = "Ciencia Ficción",
            rating = "4.9",
            duration = "2h 49m",
            pricePerTicket = 13000.0,
            imageRes = R.drawable.poster_interstellar
        )
    )
}

// ==========================================
// 3. MAIN ACTIVITY
// ==========================================
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    CinemaScreen()
                }
            }
        }
    }
}

// ==========================================
// 4. PANTALLA PRINCIPAL
// ==========================================
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun CinemaScreen() {
    val allMovies = MovieRepository.movieList
    var searchQuery by remember { mutableStateOf("") }
    var selectedMovie by remember { mutableStateOf<Movie?>(null) }

    val filteredMovies = remember(searchQuery) {
        if (searchQuery.isEmpty()) {
            allMovies
        } else {
            allMovies.filter { movie ->
                movie.title.contains(searchQuery, ignoreCase = true) ||
                        movie.genre.contains(searchQuery, ignoreCase = true)
            }
        }
    }

    Scaffold(
        topBar = {
            TopAppBar(
                title = {
                    Text(
                        text = "🎬 Sala de Cine - Cartelera",
                        fontWeight = FontWeight.Bold
                    )
                },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = MaterialTheme.colorScheme.primaryContainer,
                    titleContentColor = MaterialTheme.colorScheme.onPrimaryContainer
                )
            )
        }
    ) { paddingValues ->
        LazyColumn(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues),
            contentPadding = PaddingValues(horizontal = 16.dp, vertical = 12.dp)
        ) {
            // Campo de Búsqueda
            item {
                OutlinedTextField(
                    value = searchQuery,
                    onValueChange = { searchQuery = it },
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(bottom = 12.dp),
                    placeholder = { Text("Buscar película o género...") },
                    leadingIcon = {
                        Icon(
                            painter = painterResource(id = android.R.drawable.ic_menu_search),
                            contentDescription = "Buscar"
                        )
                    },
                    trailingIcon = {
                        if (searchQuery.isNotEmpty()) {
                            IconButton(onClick = { searchQuery = "" }) {
                                Icon(
                                    painter = painterResource(id = android.R.drawable.ic_menu_close_clear_cancel),
                                    contentDescription = "Limpiar"
                                )
                            }
                        }
                    },
                    singleLine = true,
                    shape = RoundedCornerShape(12.dp)
                )
            }

            // Encabezado
            item {
                Text(
                    text = if (searchQuery.isEmpty()) "Películas Disponibles" else "Resultados (${filteredMovies.size})",
                    fontSize = 20.sp,
                    fontWeight = FontWeight.Bold,
                    modifier = Modifier.padding(bottom = 8.dp)
                )
            }

            if (filteredMovies.isEmpty()) {
                item {
                    Box(
                        modifier = Modifier
                            .fillMaxWidth()
                            .padding(top = 32.dp),
                        contentAlignment = Alignment.Center
                    ) {
                        Text(
                            text = "No se encontraron películas",
                            fontSize = 16.sp,
                            color = MaterialTheme.colorScheme.outline
                        )
                    }
                }
            } else {
                items(
                    items = filteredMovies,
                    key = { movie -> movie.id }
                ) { movie ->
                    MovieCard(
                        movie = movie,
                        onBuyTicketsClick = { selectedMovie = movie }
                    )
                }
            }
        }

        selectedMovie?.let { movie ->
            PurchaseDialog(
                movie = movie,
                onDismiss = { selectedMovie = null }
            )
        }
    }
}

// ==========================================
// 5. DIÁLOGO INTERACTIVO DE COMPRA
// ==========================================
@Composable
fun PurchaseDialog(
    movie: Movie,
    onDismiss: () -> Unit
) {
    var ticketCount by remember { mutableIntStateOf(1) }
    val context = LocalContext.current
    val totalPrice = ticketCount * movie.pricePerTicket

    AlertDialog(
        onDismissRequest = onDismiss,
        title = {
            Text(
                text = "Comprar Entradas",
                fontWeight = FontWeight.Bold
            )
        },
        text = {
            Column {
                Text(
                    text = movie.title,
                    fontSize = 16.sp,
                    fontWeight = FontWeight.SemiBold,
                    color = MaterialTheme.colorScheme.primary
                )

                Spacer(modifier = Modifier.height(12.dp))

                Row(
                    verticalAlignment = Alignment.CenterVertically,
                    horizontalArrangement = Arrangement.SpaceBetween,
                    modifier = Modifier.fillMaxWidth()
                ) {
                    Text(text = "Cantidad de boletos:")

                    Row(
                        verticalAlignment = Alignment.CenterVertically
                    ) {
                        OutlinedButton(
                            onClick = { if (ticketCount > 1) ticketCount-- },
                            contentPadding = PaddingValues(0.dp),
                            modifier = Modifier.size(36.dp)
                        ) {
                            Text("-", fontSize = 18.sp)
                        }

                        Text(
                            text = "$ticketCount",
                            fontSize = 16.sp,
                            fontWeight = FontWeight.Bold,
                            modifier = Modifier.padding(horizontal = 12.dp)
                        )

                        OutlinedButton(
                            onClick = { ticketCount++ },
                            contentPadding = PaddingValues(0.dp),
                            modifier = Modifier.size(36.dp)
                        ) {
                            Text("+", fontSize = 18.sp)
                        }
                    }
                }

                Spacer(modifier = Modifier.height(16.dp))
                HorizontalDivider()
                Spacer(modifier = Modifier.height(12.dp))

                Row(
                    horizontalArrangement = Arrangement.SpaceBetween,
                    modifier = Modifier.fillMaxWidth()
                ) {
                    Text(text = "Total a pagar:", fontWeight = FontWeight.Bold)
                    Text(
                        text = "$${totalPrice.toInt()}",
                        fontWeight = FontWeight.Bold,
                        color = MaterialTheme.colorScheme.primary
                    )
                }
            }
        },
        confirmButton = {
            Button(
                onClick = {
                    Toast.makeText(
                        context,
                        "¡Reserva confirmada para ${movie.title}! ($ticketCount boletos)",
                        Toast.LENGTH_LONG
                    ).show()
                    onDismiss()
                }
            ) {
                Text("Confirmar Compra")
            }
        },
        dismissButton = {
            TextButton(onClick = onDismiss) {
                Text("Cancelar")
            }
        }
    )
}

// ==========================================
// 6. COMPONENTE REUTILIZABLE (MOVIE CARD)
// ==========================================
@Composable
fun MovieCard(
    movie: Movie,
    onBuyTicketsClick: () -> Unit,
    modifier: Modifier = Modifier
) {
    Card(
        modifier = modifier
            .fillMaxWidth()
            .padding(vertical = 6.dp),
        shape = RoundedCornerShape(16.dp),
        colors = CardDefaults.cardColors(
            containerColor = MaterialTheme.colorScheme.surfaceVariant
        ),
        elevation = CardDefaults.cardElevation(defaultElevation = 4.dp)
    ) {
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .padding(12.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            Image(
                painter = painterResource(id = movie.imageRes),
                contentDescription = "Póster de ${movie.title}",
                contentScale = ContentScale.Crop,
                modifier = Modifier
                    .size(width = 90.dp, height = 120.dp)
                    .clip(RoundedCornerShape(12.dp))
            )

            Spacer(modifier = Modifier.width(16.dp))

            Column(
                modifier = Modifier.weight(1f)
            ) {
                Text(
                    text = movie.title,
                    fontSize = 18.sp,
                    fontWeight = FontWeight.Bold,
                    color = MaterialTheme.colorScheme.onSurfaceVariant
                )

                Spacer(modifier = Modifier.height(4.dp))

                Text(
                    text = movie.genre,
                    fontSize = 14.sp,
                    color = MaterialTheme.colorScheme.primary
                )

                Spacer(modifier = Modifier.height(8.dp))

                Row(
                    verticalAlignment = Alignment.CenterVertically
                ) {
                    Text(
                        text = "⭐ ${movie.rating}",
                        fontSize = 13.sp,
                        fontWeight = FontWeight.Medium
                    )
                    Spacer(modifier = Modifier.width(12.dp))
                    Text(
                        text = "⏱ ${movie.duration}",
                        fontSize = 13.sp,
                        color = MaterialTheme.colorScheme.outline
                    )
                }

                Spacer(modifier = Modifier.height(8.dp))

                Button(
                    onClick = onBuyTicketsClick,
                    shape = RoundedCornerShape(8.dp),
                    contentPadding = PaddingValues(horizontal = 16.dp, vertical = 4.dp),
                    modifier = Modifier.height(32.dp)
                ) {
                    Text(text = "Comprar boletos", fontSize = 12.sp)
                }
            }
        }
    }
}

Segundo corte — Evolución de la aplicación del
negocio

Cada estudiante deberá continuar el desarrollo de la aplicación correspondiente al negocio asignado al
inicio del semestre, cuya primera versión presentó en el primer corte. El objetivo es mejorar la
aplicación aplicando los conceptos de estructura de proyectos Android, arquitectura MVVM y
almacenamiento local con Room.
No se debe desarrollar una aplicación nueva: se espera una evolución funcional del proyecto existente,
conservando su propósito original.
1. Estructura y organización del proyecto
La aplicación debe presentar una separación clara de responsabilidades:
• Modelos de datos y capa de datos (entidades, DAO, base de datos y Repository).
• ViewModel para gestionar los datos y los estados de la interfaz.
• Pantallas y componentes en Jetpack Compose, con navegación funcional.
2. Almacenamiento local con Room
• Base de datos Room con mínimo dos entidades relacionadas funcionalmente con el negocio.
• Operaciones de creación, consulta, actualización y eliminación (CRUD) sobre al menos una entidad.
• DAO, Repository y ViewModel, con Flow o StateFlow para observar la información.
• Persistencia de los datos al cerrar y volver a abrir la aplicación.
3. Funcionalidades nuevas
Implementar mínimo cinco funcionalidades nuevas, adaptadas al negocio y conectadas con los datos
almacenados en Room:
• Registro: formulario para crear registros.
• Consulta: pantalla con registros almacenados localmente.
• Edición: modificación de registros existentes.
• Eliminación o cambio de estado: según las necesidades del negocio.
• Funcionalidad complementaria: filtros, búsquedas, estadísticas, asociaciones entre entidades,
historiales u otra opción pertinente.
Las funcionalidades deben representar mejoras respecto a la primera versión. Cambios únicamente visuales
no cuentan como funcionalidades nuevas.

Página 2

4. Interfaz, navegación e ícono
Las nuevas funcionalidades deben integrarse en pantallas de Jetpack Compose, con navegación
adecuada, validaciones básicas y reutilización de componentes cuando corresponda.
La aplicación debe contar con un ícono de lanzamiento personalizado, acorde con la identidad del
negocio. No se acepta el ícono predeterminado de Android Studio. El ícono no cuenta como una de las
cinco funcionalidades nuevas.

# Cineverse-Entregable_2

@file:OptIn(androidx.compose.material3.ExperimentalMaterial3Api::class)

package com.example.cineverse_entregable_2

import android.content.Context
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.LazyRow
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.foundation.verticalScroll
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Add
import androidx.compose.material.icons.filled.Delete
import androidx.compose.material.icons.filled.Edit
import androidx.compose.material.icons.filled.Favorite
import androidx.compose.material.icons.filled.FavoriteBorder
import androidx.compose.material.icons.filled.Star
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.TextStyle
import androidx.compose.ui.text.font.FontFamily
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.input.KeyboardType
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import androidx.lifecycle.ViewModel
import androidx.lifecycle.ViewModelProvider
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import androidx.lifecycle.viewModelScope
import androidx.lifecycle.viewmodel.compose.viewModel
import androidx.navigation.NavType
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.rememberNavController
import androidx.navigation.navArgument
import androidx.room.*
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.combine
import kotlinx.coroutines.flow.stateIn
import kotlinx.coroutines.launch
import java.util.Locale

// ============================================================================
// 1. CAPA DE DATOS: ENTIDADES (ROOM)
// ============================================================================

@Entity(tableName = "movies")
data class MovieEntity(
    @field:PrimaryKey(autoGenerate = true)
    val id: Int = 0,
    val title: String,
    val genre: String,
    val rating: Double,
    val duration: String,
    val synopsis: String,
    val price: Double,
    val showtimes: String,
    val isFavorite: Boolean = false,
) {
    fun getShowtimesList(): List<String> =
        showtimes.split(",").mapNotNull { it.trim().ifEmpty { null } }
}

@Entity(
    tableName = "bookings",
    foreignKeys = [
        ForeignKey(
            entity = MovieEntity::class,
            parentColumns = ["id"],
            childColumns = ["movieId"],
            onDelete = ForeignKey.CASCADE
        )
    ],
    indices = [Index(value = ["movieId"])]
)
data class BookingEntity(
    @field:PrimaryKey(autoGenerate = true)
    val id: Int = 0,
    val movieId: Int,
    val movieTitle: String,
    val customerName: String,
    val showtime: String,
    val ticketCount: Int,
    val isVip: Boolean,
    val totalPrice: Double,
    val status: String = "Activa"
)

// ============================================================================
// 2. CAPA DE DATOS: DAOs
// ============================================================================

@Dao
interface MovieDao {
    @Query("SELECT * FROM movies ORDER BY id DESC")
    fun getAllMovies(): Flow<List<MovieEntity>>

    @Query("SELECT COUNT(*) FROM movies")
    suspend fun getMovieCount(): Int

    // IGNORE evita que un REPLACE borre la película y, por CASCADE, sus reservas
    @Insert(onConflict = OnConflictStrategy.IGNORE)
    suspend fun insertMovie(movie: MovieEntity)

    @Insert(onConflict = OnConflictStrategy.IGNORE)
    suspend fun insertAll(movies: List<MovieEntity>)

    @Update
    suspend fun updateMovie(movie: MovieEntity)

    @Delete
    suspend fun deleteMovie(movie: MovieEntity)
}

@Dao
interface BookingDao {
    @Query("SELECT * FROM bookings ORDER BY id DESC")
    fun getAllBookings(): Flow<List<BookingEntity>>

    @Insert(onConflict = OnConflictStrategy.IGNORE)
    suspend fun insertBooking(booking: BookingEntity)

    @Update
    suspend fun updateBooking(booking: BookingEntity)

    @Delete
    suspend fun deleteBooking(booking: BookingEntity)
}

// ============================================================================
// 3. CAPA DE DATOS: BASE DE DATOS ROOM
// ============================================================================

@Database(
    entities = [MovieEntity::class, BookingEntity::class],
    version = 1,
    exportSchema = false
)
abstract class CineDatabase : RoomDatabase() {
    abstract fun movieDao(): MovieDao
    abstract fun bookingDao(): BookingDao

    companion object {
        @Volatile
        private var INSTANCE: CineDatabase? = null

        fun getDatabase(context: Context): CineDatabase {
            return INSTANCE ?: synchronized(this) {
                val instance = Room.databaseBuilder(
                    context.applicationContext,
                    CineDatabase::class.java,
                    "cineverse_database"
                )
                    .fallbackToDestructiveMigration()
                    .build()
                INSTANCE = instance
                instance
            }
        }
    }
}

// ============================================================================
// 4. CAPA DE DATOS: REPOSITORIO
// ============================================================================

class CineRepository(
    private val movieDao: MovieDao,
    private val bookingDao: BookingDao
) {
    val allMovies: Flow<List<MovieEntity>> = movieDao.getAllMovies()
    val allBookings: Flow<List<BookingEntity>> = bookingDao.getAllBookings()

    suspend fun populateInitialMoviesIfEmpty() {
        if (movieDao.getMovieCount() == 0) {
            val initialMovies = listOf(
                MovieEntity(
                    title = "Inception: El Origen",
                    genre = "Ciencia Ficción",
                    rating = 4.8,
                    duration = "2h 28m",
                    synopsis = "Un ladrón que roba secretos corporativos mediante el intercambio de sueños.",
                    price = 15.0,
                    showtimes = "14:30, 17:45, 21:00"
                ),
                MovieEntity(
                    title = "Interstellar",
                    genre = "Ciencia Ficción",
                    rating = 4.9,
                    duration = "2h 49m",
                    synopsis = "Exploradores viajan a través de un agujero de gusano para salvar a la humanidad.",
                    price = 16.5,
                    showtimes = "15:00, 18:30, 22:15"
                ),
                MovieEntity(
                    title = "The Dark Knight",
                    genre = "Acción",
                    rating = 4.9,
                    duration = "2h 32m",
                    synopsis = "Batman se enfrenta al Guasón, quien busca sumir a Ciudad Gótica en el caos.",
                    price = 14.0,
                    showtimes = "16:00, 19:15, 22:00"
                ),
                MovieEntity(
                    title = "Spider-Man: Across the Spider-Verse",
                    genre = "Animación",
                    rating = 4.7,
                    duration = "2h 20m",
                    synopsis = "Miles Morales es catapultado a través del Multiverso.",
                    price = 13.5,
                    showtimes = "13:00, 15:45, 18:30"
                ),
                MovieEntity(
                    title = "Oppenheimer",
                    genre = "Drama",
                    rating = 4.6,
                    duration = "3h 00m",
                    synopsis = "La historia de J. Robert Oppenheimer y el desarrollo de la bomba atómica.",
                    price = 17.0,
                    showtimes = "14:00, 17:30, 21:00"
                ),
                MovieEntity(
                    title = "Avatar: El Camino del Agua",
                    genre = "Aventura",
                    rating = 4.5,
                    duration = "3h 12m",
                    synopsis = "Jake Sully protege a su familia en Pandora ante una nueva amenaza.",
                    price = 18.0,
                    showtimes = "15:30, 19:00, 22:30"
                )
            )
            movieDao.insertAll(initialMovies)
        }
    }

    suspend fun insertMovie(movie: MovieEntity) = movieDao.insertMovie(movie)
    suspend fun updateMovie(movie: MovieEntity) = movieDao.updateMovie(movie)
    suspend fun deleteMovie(movie: MovieEntity) = movieDao.deleteMovie(movie)

    suspend fun insertBooking(booking: BookingEntity) = bookingDao.insertBooking(booking)
    suspend fun updateBooking(booking: BookingEntity) = bookingDao.updateBooking(booking)
    suspend fun deleteBooking(booking: BookingEntity) = bookingDao.deleteBooking(booking)
}

// ============================================================================
// 5. VIEWMODEL Y ESTADO DE LA INTERFAZ (MVVM)
// ============================================================================

data class CinemaStats(
    val totalMovies: Int = 0,
    val activeBookings: Int = 0,
    val canceledBookings: Int = 0,
    val totalTicketsSold: Int = 0,
    val totalRevenue: Double = 0.0
)

class CineViewModel(private val repository: CineRepository) : ViewModel() {

    init {
        viewModelScope.launch {
            repository.populateInitialMoviesIfEmpty()
        }
    }

    val movies: StateFlow<List<MovieEntity>> = repository.allMovies
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), emptyList())

    val bookings: StateFlow<List<BookingEntity>> = repository.allBookings
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), emptyList())

    val stats: StateFlow<CinemaStats> = combine(movies, bookings) { movieList, bookingList ->
        val (active, canceled) = bookingList.partition { it.status == "Activa" }
        CinemaStats(
            totalMovies = movieList.size,
            activeBookings = active.size,
            canceledBookings = canceled.size,
            totalTicketsSold = active.sumOf { it.ticketCount },
            totalRevenue = active.sumOf { it.totalPrice }
        )
    }.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), CinemaStats())

    fun addMovie(
        title: String,
        genre: String,
        rating: Double,
        duration: String,
        synopsis: String,
        price: Double,
        showtimes: String
    ) {
        viewModelScope.launch {
            repository.insertMovie(
                MovieEntity(
                    title = title,
                    genre = genre,
                    rating = rating,
                    duration = duration,
                    synopsis = synopsis,
                    price = price,
                    showtimes = showtimes
                )
            )
        }
    }

    fun updateMovie(movie: MovieEntity) {
        viewModelScope.launch {
            repository.updateMovie(movie)
        }
    }

    fun deleteMovie(movie: MovieEntity) {
        viewModelScope.launch {
            repository.deleteMovie(movie)
        }
    }

    fun toggleFavorite(movie: MovieEntity) {
        viewModelScope.launch {
            repository.updateMovie(movie.copy(isFavorite = !movie.isFavorite))
        }
    }

    fun createBooking(
        movie: MovieEntity,
        customerName: String,
        showtime: String,
        ticketCount: Int,
        isVip: Boolean,
        totalPrice: Double
    ) {
        viewModelScope.launch {
            repository.insertBooking(
                BookingEntity(
                    movieId = movie.id,
                    movieTitle = movie.title,
                    customerName = customerName,
                    showtime = showtime,
                    ticketCount = ticketCount,
                    isVip = isVip,
                    totalPrice = totalPrice,
                    status = "Activa"
                )
            )
        }
    }

    fun toggleBookingStatus(booking: BookingEntity) {
        val newStatus = if (booking.status == "Activa") "Cancelada" else "Activa"
        viewModelScope.launch {
            repository.updateBooking(booking.copy(status = newStatus))
        }
    }

    fun deleteBooking(booking: BookingEntity) {
        viewModelScope.launch {
            repository.deleteBooking(booking)
        }
    }
}

class CineViewModelFactory(private val repository: CineRepository) : ViewModelProvider.Factory {
    override fun <T : ViewModel> create(modelClass: Class<T>): T {
        if (modelClass.isAssignableFrom(CineViewModel::class.java)) {
            @Suppress("UNCHECKED_CAST")
            return CineViewModel(repository) as T
        }
        throw IllegalArgumentException("Unknown ViewModel class")
    }
}

// ============================================================================
// 6. TEMA MATERIAL 3 (COLORES, TIPOGRAFÍA Y ESQUEMA)
// ============================================================================

val DarkBackground = Color(0xFF121214)
val SurfaceDark = Color(0xFF1E1E24)
val PrimaryGold = Color(0xFFFFC107)
val SecondaryBlue = Color(0xFF2196F3)
val TextLight = Color(0xFFEEEEEE)
val TextGray = Color(0xFFAAAAAA)

val CineTypography = Typography(
    titleLarge = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Bold,
        fontSize = 22.sp,
        color = TextLight
    ),
    bodyMedium = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 14.sp,
        color = TextGray
    )
)

private val DarkColorScheme = darkColorScheme(
    primary = PrimaryGold,
    secondary = SecondaryBlue,
    background = DarkBackground,
    surface = SurfaceDark,
    onPrimary = DarkBackground,
    onBackground = TextLight,
    onSurface = TextLight
)

@Composable
fun CineVerseTheme(content: @Composable () -> Unit) {
    MaterialTheme(
        colorScheme = DarkColorScheme,
        typography = CineTypography,
        content = content
    )
}

// ============================================================================
// 7. COMPONENTES REUTILIZABLES (@Composable)
// ============================================================================

@Composable
fun HeaderBanner(title: String, subtitle: String) {
    Column(
        modifier = Modifier
            .fillMaxWidth()
            .background(MaterialTheme.colorScheme.surface)
            .padding(16.dp)
    ) {
        Text(
            text = title,
            style = MaterialTheme.typography.titleLarge,
            color = MaterialTheme.colorScheme.primary,
            fontWeight = FontWeight.Bold
        )
        Text(
            text = subtitle,
            style = MaterialTheme.typography.bodyMedium
        )
    }
}

@Composable
fun MovieCard(
    movie: MovieEntity,
    onMovieClick: (MovieEntity) -> Unit,
    onFavoriteToggle: (MovieEntity) -> Unit,
    onEditClick: ((MovieEntity) -> Unit)? = null,
    onDeleteClick: ((MovieEntity) -> Unit)? = null
) {
    val formattedPrice = String.format(Locale.US, "%.2f", movie.price)

    Card(
        modifier = Modifier
            .fillMaxWidth()
            .padding(vertical = 6.dp)
            .clickable { onMovieClick(movie) },
        colors = CardDefaults.cardColors(containerColor = MaterialTheme.colorScheme.surface)
    ) {
        Column(modifier = Modifier.padding(16.dp)) {
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.SpaceBetween,
                verticalAlignment = Alignment.CenterVertically
            ) {
                Column(modifier = Modifier.weight(1f)) {
                    Text(
                        text = movie.title,
                        style = MaterialTheme.typography.titleMedium,
                        fontWeight = FontWeight.Bold,
                        color = MaterialTheme.colorScheme.onSurface
                    )
                    Spacer(modifier = Modifier.height(4.dp))
                    Text(
                        text = "${movie.genre} • ${movie.duration} • \$$formattedPrice",
                        style = MaterialTheme.typography.bodySmall,
                        color = MaterialTheme.colorScheme.onSurface.copy(alpha = 0.75f)
                    )
                    Spacer(modifier = Modifier.height(4.dp))
                    Row(verticalAlignment = Alignment.CenterVertically) {
                        Icon(
                            imageVector = Icons.Default.Star,
                            contentDescription = "Rating",
                            tint = MaterialTheme.colorScheme.primary,
                            modifier = Modifier.size(16.dp)
                        )
                        Spacer(modifier = Modifier.width(4.dp))
                        Text(
                            text = movie.rating.toString(),
                            style = MaterialTheme.typography.bodySmall,
                            fontWeight = FontWeight.Bold
                        )
                    }
                }

                Row {
                    IconButton(onClick = { onFavoriteToggle(movie) }) {
                        Icon(
                            imageVector = if (movie.isFavorite) Icons.Default.Favorite else Icons.Default.FavoriteBorder,
                            contentDescription = "Favorito",
                            tint = if (movie.isFavorite) MaterialTheme.colorScheme.primary else MaterialTheme.colorScheme.onSurface
                        )
                    }
                    if (onEditClick != null) {
                        IconButton(onClick = { onEditClick(movie) }) {
                            Icon(
                                imageVector = Icons.Default.Edit,
                                contentDescription = "Editar película",
                                tint = MaterialTheme.colorScheme.secondary
                            )
                        }
                    }
                    if (onDeleteClick != null) {
                        IconButton(onClick = { onDeleteClick(movie) }) {
                            Icon(
                                imageVector = Icons.Default.Delete,
                                contentDescription = "Eliminar película",
                                tint = Color(0xFFEF5350)
                            )
                        }
                    }
                }
            }
        }
    }
}

@Composable
fun BookingCard(
    booking: BookingEntity,
    onToggleStatus: (BookingEntity) -> Unit,
    onDelete: (BookingEntity) -> Unit
) {
    val isActive = booking.status == "Activa"
    val formattedTotal = String.format(Locale.US, "%.2f", booking.totalPrice)

    Card(
        modifier = Modifier
            .fillMaxWidth()
            .padding(vertical = 6.dp),
        colors = CardDefaults.cardColors(containerColor = MaterialTheme.colorScheme.surface)
    ) {
        Column(modifier = Modifier.padding(16.dp)) {
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.SpaceBetween,
                verticalAlignment = Alignment.CenterVertically
            ) {
                Text(
                    text = booking.movieTitle,
                    style = MaterialTheme.typography.titleMedium,
                    fontWeight = FontWeight.Bold,
                    modifier = Modifier.weight(1f)
                )
                AssistChip(
                    onClick = { onToggleStatus(booking) },
                    label = {
                        Text(
                            text = booking.status,
                            color = if (isActive) Color(0xFF4CAF50) else Color(0xFFEF5350),
                            fontWeight = FontWeight.Bold
                        )
                    }
                )
            }
            Spacer(modifier = Modifier.height(4.dp))
            Text("Cliente: ${booking.customerName}", style = MaterialTheme.typography.bodyMedium)
            Text(
                text = "Función: ${booking.showtime} • ${booking.ticketCount} boleto(s) ${if (booking.isVip) "(VIP)" else "(Estándar)"}",
                style = MaterialTheme.typography.bodySmall
            )
            Spacer(modifier = Modifier.height(8.dp))
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.SpaceBetween,
                verticalAlignment = Alignment.CenterVertically
            ) {
                Text(
                    text = "Total: \$$formattedTotal",
                    style = MaterialTheme.typography.titleMedium,
                    color = MaterialTheme.colorScheme.primary,
                    fontWeight = FontWeight.Bold
                )
                Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                    OutlinedButton(onClick = { onToggleStatus(booking) }) {
                        Text(if (isActive) "Cancelar" else "Reactivar")
                    }
                    IconButton(onClick = { onDelete(booking) }) {
                        Icon(
                            imageVector = Icons.Default.Delete,
                            contentDescription = "Eliminar reserva",
                            tint = Color(0xFFEF5350)
                        )
                    }
                }
            }
        }
    }
}

// ============================================================================
// 8. PANTALLAS DE LA APLICACIÓN (JETPACK COMPOSE)
// ============================================================================

@Composable
fun HomeScreen(
    movies: List<MovieEntity>,
    onMovieSelect: (MovieEntity) -> Unit,
    onFavoriteToggle: (MovieEntity) -> Unit,
    onAddMovieClick: () -> Unit,
    onEditMovieClick: (MovieEntity) -> Unit,
    onDeleteMovieClick: (MovieEntity) -> Unit,
    onNavigateToFavorites: () -> Unit,
    onNavigateToBookings: () -> Unit,
    onNavigateToStats: () -> Unit
) {
    var searchQuery by remember { mutableStateOf("") }

    val filteredMovies = remember(searchQuery, movies) {
        movies.filter {
            it.title.contains(searchQuery, ignoreCase = true) ||
                    it.genre.contains(searchQuery, ignoreCase = true)
        }
    }

    Scaffold(
        floatingActionButton = {
            FloatingActionButton(
                onClick = onAddMovieClick,
                containerColor = MaterialTheme.colorScheme.primary
            ) {
                Icon(Icons.Default.Add, contentDescription = "Nueva Película")
            }
        }
    ) { innerPadding ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(innerPadding)
        ) {
            HeaderBanner(title = "CineVerse", subtitle = "Cartelera y Gestión Local (Room)")

            Column(modifier = Modifier.padding(16.dp)) {
                OutlinedTextField(
                    value = searchQuery,
                    onValueChange = { searchQuery = it },
                    label = { Text("Buscar película o género...") },
                    modifier = Modifier.fillMaxWidth(),
                    singleLine = true
                )

                Spacer(modifier = Modifier.height(8.dp))

                Row(
                    modifier = Modifier.fillMaxWidth(),
                    horizontalArrangement = Arrangement.spacedBy(6.dp)
                ) {
                    Button(
                        onClick = onNavigateToBookings,
                        modifier = Modifier.weight(1f),
                        contentPadding = PaddingValues(horizontal = 8.dp)
                    ) {
                        Text("Reservas", maxLines = 1)
                    }
                    OutlinedButton(
                        onClick = onNavigateToFavorites,
                        modifier = Modifier.weight(1f),
                        contentPadding = PaddingValues(horizontal = 8.dp)
                    ) {
                        Text("Favoritos", maxLines = 1)
                    }
                    OutlinedButton(
                        onClick = onNavigateToStats,
                        modifier = Modifier.weight(1f),
                        contentPadding = PaddingValues(horizontal = 8.dp)
                    ) {
                        Text("Stats", maxLines = 1)
                    }
                }

                Spacer(modifier = Modifier.height(12.dp))

                LazyColumn(modifier = Modifier.fillMaxSize()) {
                    items(filteredMovies, key = { it.id }) { movie ->
                        MovieCard(
                            movie = movie,
                            onMovieClick = onMovieSelect,
                            onFavoriteToggle = onFavoriteToggle,
                            onEditClick = onEditMovieClick,
                            onDeleteClick = onDeleteMovieClick
                        )
                    }
                }
            }
        }
    }
}

@Composable
fun MovieFormScreen(
    existingMovie: MovieEntity?,
    onSaveNew: (String, String, Double, String, String, Double, String) -> Unit,
    onUpdateExisting: (MovieEntity) -> Unit,
    onCancel: () -> Unit
) {
    val isEditing = existingMovie != null

    var title by remember { mutableStateOf(existingMovie?.title ?: "") }
    var genre by remember { mutableStateOf(existingMovie?.genre ?: "") }
    var duration by remember { mutableStateOf(existingMovie?.duration ?: "") }
    var ratingText by remember { mutableStateOf(existingMovie?.rating?.toString() ?: "4.5") }
    var priceText by remember { mutableStateOf(existingMovie?.price?.toString() ?: "") }
    var showtimes by remember { mutableStateOf(existingMovie?.showtimes ?: "15:00, 18:30, 21:00") }
    var synopsis by remember { mutableStateOf(existingMovie?.synopsis ?: "") }
    var errorMessage by remember { mutableStateOf<String?>(null) }

    Column(modifier = Modifier.fillMaxSize()) {
        HeaderBanner(
            title = if (isEditing) "Editar Película" else "Registrar Película",
            subtitle = "Almacenamiento local en Room"
        )

        Column(
            modifier = Modifier
                .padding(16.dp)
                .verticalScroll(rememberScrollState()),
            verticalArrangement = Arrangement.spacedBy(10.dp)
        ) {
            OutlinedTextField(
                value = title,
                onValueChange = { title = it },
                label = { Text("Título de la película *") },
                modifier = Modifier.fillMaxWidth(),
                singleLine = true
            )
            OutlinedTextField(
                value = genre,
                onValueChange = { genre = it },
                label = { Text("Género (ej. Acción, Drama) *") },
                modifier = Modifier.fillMaxWidth(),
                singleLine = true
            )
            Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                OutlinedTextField(
                    value = duration,
                    onValueChange = { duration = it },
                    label = { Text("Duración (ej. 2h 15m) *") },
                    modifier = Modifier.weight(1f),
                    singleLine = true
                )
                OutlinedTextField(
                    value = ratingText,
                    onValueChange = { ratingText = it },
                    label = { Text("Calificación (0-5)") },
                    keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Decimal),
                    modifier = Modifier.weight(1f),
                    singleLine = true
                )
            }
            OutlinedTextField(
                value = priceText,
                onValueChange = { priceText = it },
                label = { Text("Precio del boleto (\$) *") },
                keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Decimal),
                modifier = Modifier.fillMaxWidth(),
                singleLine = true
            )
            OutlinedTextField(
                value = showtimes,
                onValueChange = { showtimes = it },
                label = { Text("Horarios (separados por coma) *") },
                modifier = Modifier.fillMaxWidth(),
                singleLine = true
            )
            OutlinedTextField(
                value = synopsis,
                onValueChange = { synopsis = it },
                label = { Text("Sinopsis *") },
                modifier = Modifier.fillMaxWidth(),
                minLines = 3
            )

            if (errorMessage != null) {
                Text(
                    text = errorMessage!!,
                    color = MaterialTheme.colorScheme.error,
                    style = MaterialTheme.typography.bodySmall
                )
            }

            Spacer(modifier = Modifier.height(8.dp))

            Button(
                onClick = {
                    val price = priceText.replace(',', '.').toDoubleOrNull()
                    val rating = ratingText.replace(',', '.').toDoubleOrNull() ?: 4.5

                    when {
                        title.isBlank() || genre.isBlank() || duration.isBlank() || synopsis.isBlank() || showtimes.isBlank() -> {
                            errorMessage = "Todos los campos marcados con * son obligatorios."
                        }
                        (price == null || price <= 0.0) -> {
                            errorMessage = "Ingresa un precio válido mayor a 0."
                        }
                        rating !in 0.0..5.0 -> {
                            errorMessage = "La calificación debe estar entre 0.0 y 5.0."
                        }
                        else -> {
                            if (existingMovie != null) {
                                onUpdateExisting(
                                    existingMovie.copy(
                                        title = title.trim(),
                                        genre = genre.trim(),
                                        duration = duration.trim(),
                                        rating = rating,
                                        price = price,
                                        showtimes = showtimes.trim(),
                                        synopsis = synopsis.trim()
                                    )
                                )
                            } else {
                                onSaveNew(
                                    title.trim(),
                                    genre.trim(),
                                    rating,
                                    duration.trim(),
                                    synopsis.trim(),
                                    price,
                                    showtimes.trim()
                                )
                            }
                        }
                    }
                },
                modifier = Modifier.fillMaxWidth()
            ) {
                Text(if (isEditing) "Guardar Cambios" else "Registrar en Cartelera")
            }

            OutlinedButton(
                onClick = onCancel,
                modifier = Modifier.fillMaxWidth()
            ) {
                Text("Cancelar")
            }
        }
    }
}

@Composable
fun BookingScreen(
    movie: MovieEntity,
    onConfirmBooking: (MovieEntity, String, String, Int, Boolean, Double) -> Unit,
    onBack: () -> Unit
) {
    val showtimesList = remember(movie) { movie.getShowtimesList() }
    var customerName by remember { mutableStateOf("") }
    var selectedShowtime by remember { mutableStateOf(showtimesList.firstOrNull() ?: "18:00") }
    var ticketCount by remember { mutableIntStateOf(1) }
    var isVip by remember { mutableStateOf(false) }
    var errorMessage by remember { mutableStateOf<String?>(null) }

    val vipSurcharge = if (isVip) 5.0 else 0.0
    val totalPrice = (movie.price + vipSurcharge) * ticketCount
    val formattedTotal = String.format(Locale.US, "%.2f", totalPrice)

    Column(modifier = Modifier.fillMaxSize()) {
        HeaderBanner(title = "Reservar Entradas", subtitle = movie.title)

        Column(
            modifier = Modifier
                .padding(16.dp)
                .fillMaxSize()
                .verticalScroll(rememberScrollState()),
            verticalArrangement = Arrangement.SpaceBetween
        ) {
            Column {
                Text(text = "Sinopsis", style = MaterialTheme.typography.titleMedium)
                Text(text = movie.synopsis, style = MaterialTheme.typography.bodyMedium)

                Spacer(modifier = Modifier.height(14.dp))

                OutlinedTextField(
                    value = customerName,
                    onValueChange = { customerName = it },
                    label = { Text("Nombre del cliente *") },
                    modifier = Modifier.fillMaxWidth(),
                    singleLine = true
                )

                Spacer(modifier = Modifier.height(14.dp))

                Text(text = "Selecciona Horario", style = MaterialTheme.typography.titleMedium)
                Spacer(modifier = Modifier.height(6.dp))

                LazyRow(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                    items(showtimesList) { time ->
                        FilterChip(
                            selected = (selectedShowtime == time),
                            onClick = { selectedShowtime = time },
                            label = { Text(time) }
                        )
                    }
                }

                Spacer(modifier = Modifier.height(14.dp))

                Text(text = "Cantidad de Boletos", style = MaterialTheme.typography.titleMedium)
                Row(
                    verticalAlignment = Alignment.CenterVertically,
                    horizontalArrangement = Arrangement.spacedBy(16.dp)
                ) {
                    Button(
                        onClick = { if (ticketCount > 1) ticketCount-- },
                        enabled = ticketCount > 1
                    ) { Text("-") }

                    Text(text = ticketCount.toString(), style = MaterialTheme.typography.titleLarge)

                    Button(
                        onClick = { if (ticketCount < 10) ticketCount++ },
                        enabled = ticketCount < 10
                    ) { Text("+") }
                }

                Spacer(modifier = Modifier.height(12.dp))

                Row(
                    verticalAlignment = Alignment.CenterVertically,
                    horizontalArrangement = Arrangement.SpaceBetween,
                    modifier = Modifier.fillMaxWidth()
                ) {
                    Text("Experiencia VIP (+ \$5.00/boleto)")
                    Switch(checked = isVip, onCheckedChange = { isVip = it })
                }

                if (errorMessage != null) {
                    Text(
                        text = errorMessage!!,
                        color = MaterialTheme.colorScheme.error,
                        style = MaterialTheme.typography.bodySmall
                    )
                }
            }

            Spacer(modifier = Modifier.height(16.dp))

            Card(
                modifier = Modifier.fillMaxWidth(),
                colors = CardDefaults.cardColors(containerColor = MaterialTheme.colorScheme.surface)
            ) {
                Column(modifier = Modifier.padding(16.dp)) {
                    Text(
                        text = "Total a pagar: \$$formattedTotal",
                        style = MaterialTheme.typography.titleLarge,
                        color = MaterialTheme.colorScheme.primary
                    )
                    Spacer(modifier = Modifier.height(8.dp))
                    Button(
                        onClick = {
                            if (customerName.isBlank()) {
                                errorMessage = "Por favor ingresa el nombre del cliente."
                            } else {
                                onConfirmBooking(
                                    movie,
                                    customerName.trim(),
                                    selectedShowtime,
                                    ticketCount,
                                    isVip,
                                    totalPrice
                                )
                            }
                        },
                        modifier = Modifier.fillMaxWidth()
                    ) {
                        Text("Confirmar y Guardar Reserva")
                    }
                    Spacer(modifier = Modifier.height(6.dp))
                    OutlinedButton(
                        onClick = onBack,
                        modifier = Modifier.fillMaxWidth()
                    ) {
                        Text("Volver")
                    }
                }
            }
        }
    }
}

@Composable
fun BookingsHistoryScreen(
    bookings: List<BookingEntity>,
    onToggleStatus: (BookingEntity) -> Unit,
    onDeleteBooking: (BookingEntity) -> Unit,
    onBack: () -> Unit
) {
    var selectedFilter by remember { mutableStateOf("Todas") }
    val filters = listOf("Todas", "Activa", "Cancelada")

    val filteredBookings = remember(bookings, selectedFilter) {
        if (selectedFilter == "Todas") bookings
        else bookings.filter { it.status == selectedFilter }
    }

    Column(modifier = Modifier.fillMaxSize()) {
        HeaderBanner(
            title = "Historial de Reservas",
            subtitle = "Registros almacenados en Room"
        )

        Column(modifier = Modifier.padding(16.dp)) {
            Button(onClick = onBack, modifier = Modifier.fillMaxWidth()) {
                Text("Volver a la cartelera")
            }

            Spacer(modifier = Modifier.height(10.dp))

            Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                filters.forEach { filter ->
                    FilterChip(
                        selected = selectedFilter == filter,
                        onClick = { selectedFilter = filter },
                        label = { Text(filter) }
                    )
                }
            }

            Spacer(modifier = Modifier.height(10.dp))

            if (filteredBookings.isEmpty()) {
                Box(modifier = Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
                    Text("No hay reservas registradas en esta categoría.")
                }
            } else {
                LazyColumn {
                    items(filteredBookings, key = { it.id }) { booking ->
                        BookingCard(
                            booking = booking,
                            onToggleStatus = onToggleStatus,
                            onDelete = onDeleteBooking
                        )
                    }
                }
            }
        }
    }
}

@Composable
fun FavoritesScreen(
    favoriteMovies: List<MovieEntity>,
    onMovieSelect: (MovieEntity) -> Unit,
    onFavoriteToggle: (MovieEntity) -> Unit,
    onBack: () -> Unit
) {
    Column(modifier = Modifier.fillMaxSize()) {
        HeaderBanner(title = "Mis Favoritos", subtitle = "Guardados localmente en Room")

        Column(modifier = Modifier.padding(16.dp)) {
            Button(onClick = onBack, modifier = Modifier.fillMaxWidth()) {
                Text("Volver a la cartelera")
            }

            Spacer(modifier = Modifier.height(16.dp))

            if (favoriteMovies.isEmpty()) {
                Box(modifier = Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
                    Text("No tienes películas marcadas como favoritas.")
                }
            } else {
                LazyColumn {
                    items(favoriteMovies, key = { it.id }) { movie ->
                        MovieCard(
                            movie = movie,
                            onMovieClick = onMovieSelect,
                            onFavoriteToggle = onFavoriteToggle
                        )
                    }
                }
            }
        }
    }
}

@Composable
fun StatsScreen(
    stats: CinemaStats,
    onBack: () -> Unit
) {
    val formattedRevenue = String.format(Locale.US, "%.2f", stats.totalRevenue)

    Column(modifier = Modifier.fillMaxSize()) {
        HeaderBanner(
            title = "Estadísticas del Cine",
            subtitle = "Resumen financiero y operativo en tiempo real"
        )

        Column(
            modifier = Modifier.padding(16.dp),
            verticalArrangement = Arrangement.spacedBy(12.dp)
        ) {
            StatItemCard(title = "Ingresos Totales (Reservas Activas)", value = "\$$formattedRevenue", highlight = true)
            StatItemCard(title = "Boletos Vendidos Activos", value = "${stats.totalTicketsSold} boletos")
            StatItemCard(title = "Películas en Cartelera", value = "${stats.totalMovies} títulos")
            StatItemCard(title = "Reservas Activas vs Canceladas", value = "${stats.activeBookings} activas / ${stats.canceledBookings} canceladas")

            Spacer(modifier = Modifier.height(12.dp))

            Button(onClick = onBack, modifier = Modifier.fillMaxWidth()) {
                Text("Volver a la cartelera")
            }
        }
    }
}

@Composable
private fun StatItemCard(title: String, value: String, highlight: Boolean = false) {
    Card(
        modifier = Modifier.fillMaxWidth(),
        colors = CardDefaults.cardColors(containerColor = MaterialTheme.colorScheme.surface)
    ) {
        Column(modifier = Modifier.padding(16.dp)) {
            Text(text = title, style = MaterialTheme.typography.bodyMedium)
            Spacer(modifier = Modifier.height(4.dp))
            Text(
                text = value,
                style = MaterialTheme.typography.titleLarge,
                fontWeight = FontWeight.Bold,
                color = if (highlight) MaterialTheme.colorScheme.primary else MaterialTheme.colorScheme.onSurface
            )
        }
    }
}

// ============================================================================
// 9. ACTIVIDAD PRINCIPAL Y NAVEGACIÓN (MainActivity)
// ============================================================================

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val database = CineDatabase.getDatabase(applicationContext)
        val repository = CineRepository(database.movieDao(), database.bookingDao())
        val viewModelFactory = CineViewModelFactory(repository)

        setContent {
            CineVerseTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    val viewModel: CineViewModel = viewModel(factory = viewModelFactory)
                    CineApp(viewModel = viewModel)
                }
            }
        }
    }
}

@Composable
fun CineApp(viewModel: CineViewModel) {
    val navController = rememberNavController()

    val movies by viewModel.movies.collectAsStateWithLifecycle()
    val bookings by viewModel.bookings.collectAsStateWithLifecycle()
    val stats by viewModel.stats.collectAsStateWithLifecycle()

    NavHost(navController = navController, startDestination = "home") {

        composable("home") {
            HomeScreen(
                movies = movies,
                onMovieSelect = { movie -> navController.navigate("booking/${movie.id}") },
                onFavoriteToggle = { movie -> viewModel.toggleFavorite(movie) },
                onAddMovieClick = { navController.navigate("movie_form/-1") },
                onEditMovieClick = { movie -> navController.navigate("movie_form/${movie.id}") },
                onDeleteMovieClick = { movie -> viewModel.deleteMovie(movie) },
                onNavigateToFavorites = { navController.navigate("favorites") },
                onNavigateToBookings = { navController.navigate("bookings") },
                onNavigateToStats = { navController.navigate("stats") }
            )
        }

        composable(
            route = "movie_form/{movieId}",
            arguments = listOf(navArgument("movieId") { type = NavType.IntType })
        ) { backStackEntry ->
            val movieId = backStackEntry.arguments?.getInt("movieId") ?: -1
            val existingMovie = movies.firstOrNull { it.id == movieId }

            MovieFormScreen(
                existingMovie = existingMovie,
                onSaveNew = { title, genre, rating, duration, synopsis, price, showtimes ->
                    viewModel.addMovie(title, genre, rating, duration, synopsis, price, showtimes)
                    navController.popBackStack()
                },
                onUpdateExisting = { updatedMovie ->
                    viewModel.updateMovie(updatedMovie)
                    navController.popBackStack()
                },
                onCancel = { navController.popBackStack() }
            )
        }

        composable(
            route = "booking/{movieId}",
            arguments = listOf(navArgument("movieId") { type = NavType.IntType })
        ) { backStackEntry ->
            val movieId = backStackEntry.arguments?.getInt("movieId") ?: -1
            val selectedMovie = movies.firstOrNull { it.id == movieId }

            selectedMovie?.let { movie ->
                BookingScreen(
                    movie = movie,
                    onConfirmBooking = { targetMovie, customer, time, count, vip, total ->
                        viewModel.createBooking(targetMovie, customer, time, count, vip, total)
                        navController.navigate("bookings") {
                            popUpTo("home")
                        }
                    },
                    onBack = { navController.popBackStack() }
                )
            }
        }

        composable("bookings") {
            BookingsHistoryScreen(
                bookings = bookings,
                onToggleStatus = { viewModel.toggleBookingStatus(it) },
                onDeleteBooking = { viewModel.deleteBooking(it) },
                onBack = { navController.popBackStack() }
            )
        }

        composable("favorites") {
            FavoritesScreen(
                favoriteMovies = movies.filter { it.isFavorite },
                onMovieSelect = { movie -> navController.navigate("booking/${movie.id}") },
                onFavoriteToggle = { viewModel.toggleFavorite(it) },
                onBack = { navController.popBackStack() }
            )
        }

        composable("stats") {
            StatsScreen(
                stats = stats,
                onBack = { navController.popBackStack() }
            )
        }
    }
}


PROYECTO FINAL · TERCER CORTE
Evolución de la aplicación móvil
Desarrollo de Aplicativos Móviles | Kotlin · Jetpack Compose · Room · Retrofit · Sensores ·
Cámara

1. Propósito del proyecto
El objetivo es convertir la aplicación desarrollada durante el semestre en una solución más completa,
integrando comunicación con servicios externos, almacenamiento local, gestión de usuarios y
funcionalidades del dispositivo. No se debe crear una aplicación nueva: se espera conservar y mejorar las
funcionalidades existentes, con una integración coherente con el negocio.
2. Requisitos obligatorios
2.1. API propia — CRUD remoto completo
Implementar una API REST para administrar al menos un recurso principal del negocio (por ejemplo,
productos, pedidos, reservas o solicitudes). Puede utilizarse MockAPI o un backend propio; no se exige
desarrollar un servidor desde cero.
Operación Método Qué debe demostrarse
Consultar GET Obtener y visualizar registros del servidor.
Crear POST Registrar datos nuevos remotamente.
Actualizar PUT / PATCH Modificar un registro remoto existente.
Eliminar DELETE Eliminar un registro en el servidor.
Las operaciones deben ser reales, reflejarse en la interfaz y utilizar Retrofit, modelos de datos, Repository y
ViewModel. No se aceptan operaciones simuladas exclusivamente en memoria.
2.2. Segunda API — consulta de información externa
Consumir una API externa e independiente de la anterior, relacionada con el negocio. Basta con una
consulta GET que muestre información útil: por ejemplo, clima para turismo, tasas de cambio para una
tienda o información bibliográfica para una librería. Se debe explicar para qué sirve y manejar carga,
ausencia de datos y errores.
No cuenta como segunda API otro recurso del mismo proyecto MockAPI ni una consulta sin relación con la
aplicación.
2.3. Almacenamiento local con Room
Se debe mantener Room funcional, con datos persistentes después de cerrar y reabrir la aplicación. Puede
utilizarse para funcionalidades locales (favoritos, historial, preferencias), para guardar información remota o
para combinar ambas. No basta con conservar las clases de Room sin utilizarlas; tampoco se exige
sincronización automática con la API.

APLICATIVOS MÓVILES / PROYECTO FINAL 2
2.4. Inicio de sesión y multiusuario
Implementar inicio y cierre de sesión básicos con al menos dos usuarios de prueba, locales o remotos. Debe
existir al menos una funcionalidad cuyos datos dependan del usuario activo; al cambiar de usuario, no
deben mostrarse datos personales del anterior. No se exige autenticación real, tokens ni JWT.
2.5. Sensor físico con propósito
Integrar al menos un sensor físico de Android y utilizar sus mediciones para una acción o comportamiento
útil y coherente con el negocio. Se permite explorar sensores distintos de los vistos en clase. Debe
comprobarse su disponibilidad y gestionarse correctamente su ciclo de vida. Mostrar solo valores del sensor
no es suficiente. La cámara no cuenta como sensor para este requisito.
2.6. Cámara y fotografía recuperable
Permitir capturar una fotografía, asociarla a un registro del negocio, almacenarla persistentemente y
consultarla nuevamente, incluso después de reiniciar la aplicación. Deben manejarse los permisos y
posibles errores. La imagen puede guardarse localmente; no es obligatorio subirla a la API.
2.7. Robustez
La aplicación debe responder adecuadamente ante situaciones habituales: carga de datos, listas vacías,
errores de red, reintentos, validación de formularios, prevención de envíos duplicados, cambio de usuario,
permisos denegados, sensores no disponibles y entrada/salida de pantallas con cámara o sensores. No se
exigen pruebas automatizadas ni funcionamiento completamente offline.
3. Integración y calidad
Las nuevas funciones deben formar parte de la aplicación y aportar valor al negocio; no se aceptan
pantallas aisladas que reproduzcan sin adaptación los ejemplos de clase. Se debe conservar una estructura
razonable de pantallas Compose, ViewModels, Repositories, Retrofit y Room, y mantener operativas las
funcionalidades de los cortes anteriores.

@file:OptIn(androidx.compose.material3.ExperimentalMaterial3Api::class)

package com.example.cineverse_final

import android.Manifest
import android.content.ActivityNotFoundException
import android.content.Context
import android.content.Intent
import android.content.pm.PackageManager
import android.hardware.Sensor
import android.hardware.SensorEvent
import android.hardware.SensorEventListener
import android.hardware.SensorManager
import android.net.Uri
import android.os.Bundle
import android.os.SystemClock
import android.provider.Settings
import androidx.activity.ComponentActivity
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.compose.setContent
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.LazyRow
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.foundation.verticalScroll
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Add
import androidx.compose.material.icons.filled.Delete
import androidx.compose.material.icons.filled.Edit
import androidx.compose.material.icons.filled.Favorite
import androidx.compose.material.icons.filled.FavoriteBorder
import androidx.compose.material.icons.filled.Star
import androidx.compose.material3.*
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.SnackbarHost
import androidx.compose.material3.SnackbarHostState
import androidx.compose.material3.Surface
import androidx.compose.runtime.*
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.remember
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.TextStyle
import androidx.compose.ui.text.font.FontFamily
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.input.KeyboardType
import androidx.compose.ui.text.input.PasswordVisualTransformation
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import androidx.core.content.ContextCompat
import androidx.core.content.FileProvider
import androidx.lifecycle.Lifecycle
import androidx.lifecycle.LifecycleEventObserver
import androidx.lifecycle.ViewModel
import androidx.lifecycle.ViewModelProvider
import androidx.lifecycle.compose.LocalLifecycleOwner
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import androidx.lifecycle.viewModelScope
import androidx.lifecycle.viewmodel.compose.viewModel
import androidx.navigation.NavType
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.rememberNavController
import androidx.navigation.navArgument
import androidx.room.*
import coil.compose.AsyncImage
import com.google.gson.annotations.SerializedName
import java.io.File
import java.io.IOException
import java.net.ConnectException
import java.net.SocketTimeoutException
import java.net.UnknownHostException
import java.util.Locale
import java.util.concurrent.TimeUnit
import kotlin.math.sqrt
import kotlinx.coroutines.ExperimentalCoroutinesApi
import kotlinx.coroutines.Job
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.MutableSharedFlow
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.SharedFlow
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asSharedFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.combine
import kotlinx.coroutines.flow.flatMapLatest
import kotlinx.coroutines.flow.flowOf
import kotlinx.coroutines.flow.map
import kotlinx.coroutines.flow.stateIn
import kotlinx.coroutines.launch
import okhttp3.OkHttpClient
import retrofit2.HttpException
import retrofit2.Retrofit
import retrofit2.converter.gson.GsonConverterFactory
import retrofit2.http.Body
import retrofit2.http.DELETE
import retrofit2.http.GET
import retrofit2.http.POST
import retrofit2.http.PUT
import retrofit2.http.Path
import retrofit2.http.Query as RetrofitQuery

// ============================================================================
// ARCHIVO ORIGINAL: Data.kt
// ============================================================================

// ============================================================================
// ENTIDADES (Room v2)
// ============================================================================

@Entity(tableName = "movies", indices = [Index(value = ["remoteId"])])
data class MovieEntity(
    @field:PrimaryKey(autoGenerate = true) val id: Int = 0,
    val remoteId: String? = null,      // id del recurso en MockAPI (String)
    val title: String,
    val genre: String,
    val rating: Double,
    val duration: String,
    val synopsis: String,
    val price: Double,
    val showtimes: String,
    val photoPath: String? = null      // ruta de la foto tomada con la cámara (filesDir)
) {
    fun getShowtimesList(): List<String> =
        showtimes.split(",").mapNotNull { it.trim().ifEmpty { null } }
}

@Entity(
    tableName = "users",
    indices = [Index(value = ["username"], unique = true)]
)
data class UserEntity(
    @field:PrimaryKey(autoGenerate = true) val id: Int = 0,
    val username: String,
    val password: String,
    val displayName: String
)

@Entity(
    tableName = "bookings",
    foreignKeys = [
        ForeignKey(
            entity = MovieEntity::class,
            parentColumns = ["id"],
            childColumns = ["movieId"],
            onDelete = ForeignKey.CASCADE
        ),
        ForeignKey(
            entity = UserEntity::class,
            parentColumns = ["id"],
            childColumns = ["userId"],
            onDelete = ForeignKey.CASCADE
        )
    ],
    indices = [Index(value = ["movieId"]), Index(value = ["userId"])]
)
data class BookingEntity(
    @field:PrimaryKey(autoGenerate = true) val id: Int = 0,
    val movieId: Int,
    val userId: Int,
    val movieTitle: String,
    val customerName: String,
    val showtime: String,
    val ticketCount: Int,
    val isVip: Boolean,
    val totalPrice: Double,
    val status: String = "Activa"
)

// Favoritos por usuario (antes isFavorite era global en MovieEntity)
@Entity(
    tableName = "favorites",
    primaryKeys = ["userId", "movieId"],
    foreignKeys = [
        ForeignKey(
            entity = UserEntity::class,
            parentColumns = ["id"],
            childColumns = ["userId"],
            onDelete = ForeignKey.CASCADE
        ),
        ForeignKey(
            entity = MovieEntity::class,
            parentColumns = ["id"],
            childColumns = ["movieId"],
            onDelete = ForeignKey.CASCADE
        )
    ],
    indices = [Index(value = ["movieId"])]
)
data class FavoriteEntity(
    val userId: Int,
    val movieId: Int
)

// ============================================================================
// DAOs
// ============================================================================

@Dao
interface MovieDao {
    @Query("SELECT * FROM movies ORDER BY id DESC")
    fun getAllMovies(): Flow<List<MovieEntity>>

    @Query("SELECT * FROM movies WHERE remoteId = :remoteId LIMIT 1")
    suspend fun findByRemoteId(remoteId: String): MovieEntity?

    // Elimina localmente lo que ya no existe en el servidor
    @Query("DELETE FROM movies WHERE remoteId IS NOT NULL AND remoteId NOT IN (:keepIds)")
    suspend fun deleteRemoteNotIn(keepIds: List<String>)

    // IGNORE evita que un REPLACE borre la película y, por CASCADE, sus reservas
    @Insert(onConflict = OnConflictStrategy.IGNORE)
    suspend fun insertMovie(movie: MovieEntity): Long

    @Update
    suspend fun updateMovie(movie: MovieEntity)

    @Delete
    suspend fun deleteMovie(movie: MovieEntity)
}

@Dao
interface UserDao {
    @Query("SELECT COUNT(*) FROM users")
    suspend fun count(): Int

    @Insert(onConflict = OnConflictStrategy.IGNORE)
    suspend fun insertAll(users: List<UserEntity>)

    @Query("SELECT * FROM users WHERE username = :username AND password = :password LIMIT 1")
    suspend fun login(username: String, password: String): UserEntity?

    @Query("SELECT * FROM users WHERE id = :id LIMIT 1")
    suspend fun getById(id: Int): UserEntity?
}

@Dao
interface BookingDao {
    // Solo las reservas del usuario activo
    @Query("SELECT * FROM bookings WHERE userId = :userId ORDER BY id DESC")
    fun getBookingsForUser(userId: Int): Flow<List<BookingEntity>>

    @Insert(onConflict = OnConflictStrategy.IGNORE)
    suspend fun insertBooking(booking: BookingEntity)

    @Update
    suspend fun updateBooking(booking: BookingEntity)

    @Delete
    suspend fun deleteBooking(booking: BookingEntity)
}

@Dao
interface FavoriteDao {
    @Query("SELECT movieId FROM favorites WHERE userId = :userId")
    fun getFavoriteIds(userId: Int): Flow<List<Int>>

    @Insert(onConflict = OnConflictStrategy.IGNORE)
    suspend fun add(favorite: FavoriteEntity)

    @Query("DELETE FROM favorites WHERE userId = :userId AND movieId = :movieId")
    suspend fun remove(userId: Int, movieId: Int)
}

// ============================================================================
// BASE DE DATOS
// ============================================================================

@Database(
    entities = [MovieEntity::class, UserEntity::class, BookingEntity::class, FavoriteEntity::class],
    version = 2,
    exportSchema = false
)
abstract class CineDatabase : RoomDatabase() {
    abstract fun movieDao(): MovieDao
    abstract fun userDao(): UserDao
    abstract fun bookingDao(): BookingDao
    abstract fun favoriteDao(): FavoriteDao

    companion object {
        @Volatile
        private var INSTANCE: CineDatabase? = null

        fun getDatabase(context: Context): CineDatabase {
            return INSTANCE ?: synchronized(this) {
                val instance = Room.databaseBuilder(
                    context.applicationContext,
                    CineDatabase::class.java,
                    "cineverse_database"
                )
                    // v1 -> v2 cambia el esquema (usuarios, favoritos, remoteId, photoPath).
                    // Para la entrega se recrea la base; los datos se vuelven a bajar de MockAPI.
                    .fallbackToDestructiveMigration()
                    .build()
                INSTANCE = instance
                instance
            }
        }
    }
}

// ============================================================================
// ARCHIVO ORIGINAL: Remote.kt
// ============================================================================

// ============================================================================
// CONFIGURACIÓN: reemplaza estos valores
// ============================================================================

object ApiConfig {
    // MockAPI: https://mockapi.io -> crea proyecto y recurso "movies"
    // La URL base termina en /api/v1/ (con la barra final)
    const val MOCKAPI_BASE_URL = "https://REEMPLAZA-ESTE-ID.mockapi.io/api/v1/"

    // TMDB: https://www.themoviedb.org/settings/api (API key v3, gratuita)
    const val TMDB_API_KEY = "TU_API_KEY_TMDB"
    const val TMDB_BASE_URL = "https://api.themoviedb.org/3/"
    const val TMDB_IMAGE_BASE = "https://image.tmdb.org/t/p/w342"

    val isMockApiConfigured get() = !MOCKAPI_BASE_URL.contains("REEMPLAZA")
    val isTmdbConfigured get() = !TMDB_API_KEY.startsWith("TU_")
}

// ============================================================================
// API 1 (propia): MockAPI - CRUD remoto de películas
// ============================================================================

data class MovieDto(
    val id: String? = null,
    val title: String? = null,
    val genre: String? = null,
    val rating: Double? = null,
    val duration: String? = null,
    val synopsis: String? = null,
    val price: Double? = null,
    val showtimes: String? = null
)

interface MovieApiService {
    @GET("movies")
    suspend fun getMovies(): List<MovieDto>

    @POST("movies")
    suspend fun createMovie(@Body movie: MovieDto): MovieDto

    @PUT("movies/{id}")
    suspend fun updateMovie(@Path("id") id: String, @Body movie: MovieDto): MovieDto

    @DELETE("movies/{id}")
    suspend fun deleteMovie(@Path("id") id: String): MovieDto
}

// ============================================================================
// API 2 (externa e independiente): TMDB - información real de la película
// ============================================================================

data class TmdbSearchResponse(
    val results: List<TmdbMovie> = emptyList()
)

data class TmdbMovie(
    val id: Int = 0,
    val title: String? = null,
    val overview: String? = null,
    @SerializedName("vote_average") val voteAverage: Double? = null,
    @SerializedName("poster_path") val posterPath: String? = null,
    @SerializedName("release_date") val releaseDate: String? = null
) {
    val posterUrl: String? get() = posterPath?.let { ApiConfig.TMDB_IMAGE_BASE + it }
}

interface TmdbApiService {
    @GET("search/movie")
    suspend fun search(
        @RetrofitQuery("query") query: String,
        @RetrofitQuery("language") language: String,
        @RetrofitQuery("api_key") apiKey: String
    ): TmdbSearchResponse
}

// ============================================================================
// CLIENTES RETROFIT
// ============================================================================

object Network {
    private val client: OkHttpClient by lazy {
        OkHttpClient.Builder()
            .connectTimeout(15, TimeUnit.SECONDS)
            .readTimeout(15, TimeUnit.SECONDS)
            .writeTimeout(15, TimeUnit.SECONDS)
            .build()
    }

    val movieApi: MovieApiService by lazy {
        Retrofit.Builder()
            .baseUrl(ApiConfig.MOCKAPI_BASE_URL)
            .client(client)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
            .create(MovieApiService::class.java)
    }

    val tmdbApi: TmdbApiService by lazy {
        Retrofit.Builder()
            .baseUrl(ApiConfig.TMDB_BASE_URL)
            .client(client)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
            .create(TmdbApiService::class.java)
    }
}

// ============================================================================
// MENSAJES DE ERROR LEGIBLES
// ============================================================================

fun Throwable.toUserMessage(): String = when (this) {
    is UnknownHostException, is ConnectException -> "Sin conexión a internet."
    is SocketTimeoutException -> "El servidor tardó demasiado en responder."
    is HttpException -> when (code()) {
        401 -> "Credenciales de la API inválidas (código 401)."
        404 -> "Recurso no encontrado en el servidor (código 404)."
        else -> "Error del servidor (código ${code()})."
    }
    is IOException -> "Problema de red. Intenta de nuevo."
    else -> message ?: "Ocurrió un error inesperado."
}

// ============================================================================
// ARCHIVO ORIGINAL: Repository.kt
// ============================================================================

// ============================================================================
// SESIÓN (SharedPreferences): guarda solo el id del usuario activo
// ============================================================================

class SessionStore(context: Context) {
    private val prefs = context.applicationContext
        .getSharedPreferences("cineverse_session", Context.MODE_PRIVATE)

    var userId: Int
        get() = prefs.getInt("user_id", -1)
        set(value) {
            prefs.edit().putInt("user_id", value).apply()
        }

    fun clear() {
        prefs.edit().remove("user_id").apply()
    }
}

// ============================================================================
// MAPPERS DTO <-> ENTIDAD
// ============================================================================

private fun MovieDto.toEntity(localId: Int, photoPath: String?) = MovieEntity(
    id = localId,
    remoteId = id,
    title = title.orEmpty(),
    genre = genre.orEmpty(),
    rating = rating ?: 0.0,
    duration = duration.orEmpty(),
    synopsis = synopsis.orEmpty(),
    price = price ?: 0.0,
    showtimes = showtimes.orEmpty(),
    photoPath = photoPath
)

private fun MovieEntity.toDto() = MovieDto(
    id = remoteId,
    title = title,
    genre = genre,
    rating = rating,
    duration = duration,
    synopsis = synopsis,
    price = price,
    showtimes = showtimes
)

// ============================================================================
// REPOSITORIO: une Room + MockAPI + TMDB
// ============================================================================

class CineRepository(
    private val movieDao: MovieDao,
    private val bookingDao: BookingDao,
    private val userDao: UserDao,
    private val favoriteDao: FavoriteDao,
    private val movieApi: MovieApiService,
    private val tmdbApi: TmdbApiService
) {
    // Room es la fuente que observa la UI (sirve también como caché sin internet)
    val allMovies: Flow<List<MovieEntity>> = movieDao.getAllMovies()

    fun bookingsFor(userId: Int): Flow<List<BookingEntity>> = bookingDao.getBookingsForUser(userId)
    fun favoriteIdsFor(userId: Int): Flow<List<Int>> = favoriteDao.getFavoriteIds(userId)

    // ---------------- Usuarios ----------------

    suspend fun seedUsersIfEmpty() {
        if (userDao.count() == 0) {
            userDao.insertAll(
                listOf(
                    UserEntity(username = "cliente1", password = "1234", displayName = "Laura Gómez"),
                    UserEntity(username = "cliente2", password = "1234", displayName = "Carlos Pérez")
                )
            )
        }
    }

    suspend fun login(username: String, password: String): UserEntity? =
        userDao.login(username, password)

    suspend fun getUser(id: Int): UserEntity? = userDao.getById(id)

    // ---------------- Películas: CRUD remoto (MockAPI) + espejo en Room ----------------

    /** GET: baja el catálogo del servidor y lo refleja en Room. */
    suspend fun refreshMovies(): Result<Unit> = runCatching {
        check(ApiConfig.isMockApiConfigured) {
            "Configura la URL base de MockAPI en ApiConfig (Remote.kt)."
        }
        val remote = movieApi.getMovies()
        movieDao.deleteRemoteNotIn(remote.mapNotNull { it.id })
        remote.forEach { dto ->
            val remoteId = dto.id ?: return@forEach
            val local = movieDao.findByRemoteId(remoteId)
            val entity = dto.toEntity(localId = local?.id ?: 0, photoPath = local?.photoPath)
            if (local == null) movieDao.insertMovie(entity) else movieDao.updateMovie(entity)
        }
    }

    /** POST: crea en el servidor y guarda en Room (con la foto local). */
    suspend fun createMovie(
        title: String, genre: String, rating: Double, duration: String,
        synopsis: String, price: Double, showtimes: String, photoPath: String?
    ): Result<Unit> = runCatching {
        check(ApiConfig.isMockApiConfigured) { "Configura la URL base de MockAPI en ApiConfig (Remote.kt)." }
        val draft = MovieEntity(
            title = title, genre = genre, rating = rating, duration = duration,
            synopsis = synopsis, price = price, showtimes = showtimes, photoPath = photoPath
        )
        val created = movieApi.createMovie(draft.toDto())
        movieDao.insertMovie(created.toEntity(localId = 0, photoPath = photoPath))
        Unit
    }

    /** PUT: actualiza en el servidor y en Room. */
    suspend fun updateMovie(movie: MovieEntity): Result<Unit> = runCatching {
        val remoteId = movie.remoteId
        if (remoteId != null) movieApi.updateMovie(remoteId, movie.toDto())
        movieDao.updateMovie(movie)
    }

    /** DELETE: elimina en el servidor (404 = ya no existía) y en Room. */
    suspend fun deleteMovie(movie: MovieEntity): Result<Unit> = runCatching {
        val remoteId = movie.remoteId
        if (remoteId != null) {
            try {
                movieApi.deleteMovie(remoteId)
            } catch (e: HttpException) {
                if (e.code() != 404) throw e
            }
        }
        movieDao.deleteMovie(movie)
    }

    /** Carga películas de ejemplo en MockAPI (para cuando el servidor está vacío). */
    suspend fun seedSampleMovies(): Result<Unit> = runCatching {
        check(ApiConfig.isMockApiConfigured) { "Configura la URL base de MockAPI en ApiConfig (Remote.kt)." }
        sampleMovies.forEach { movieApi.createMovie(it) }
        refreshMovies().getOrThrow()
    }

    suspend fun updateMoviePhoto(movie: MovieEntity, photoPath: String?) {
        movieDao.updateMovie(movie.copy(photoPath = photoPath))
    }

    // ---------------- Favoritos (por usuario, solo local) ----------------

    suspend fun setFavorite(userId: Int, movieId: Int, favorite: Boolean) {
        if (favorite) favoriteDao.add(FavoriteEntity(userId, movieId))
        else favoriteDao.remove(userId, movieId)
    }

    // ---------------- Reservas (por usuario, solo local) ----------------

    suspend fun insertBooking(booking: BookingEntity) = bookingDao.insertBooking(booking)
    suspend fun updateBooking(booking: BookingEntity) = bookingDao.updateBooking(booking)
    suspend fun deleteBooking(booking: BookingEntity) = bookingDao.deleteBooking(booking)

    // ---------------- API 2: TMDB ----------------

    /** Busca la película en TMDB. null = sin resultados. */
    suspend fun searchTmdb(title: String): Result<TmdbMovie?> = runCatching {
        check(ApiConfig.isTmdbConfigured) { "Configura tu API key de TMDB en ApiConfig (Remote.kt)." }
        var results = tmdbApi.search(title, "es-ES", ApiConfig.TMDB_API_KEY).results
        if (results.isEmpty() && ':' in title) {
            results = tmdbApi.search(title.substringBefore(':').trim(), "es-ES", ApiConfig.TMDB_API_KEY).results
        }
        results.firstOrNull()
    }

    private val sampleMovies = listOf(
        MovieDto(title = "Inception", genre = "Ciencia Ficción", rating = 4.8, duration = "2h 28m",
            synopsis = "Un ladrón que roba secretos corporativos mediante el intercambio de sueños.",
            price = 15.0, showtimes = "14:30, 17:45, 21:00"),
        MovieDto(title = "Interstellar", genre = "Ciencia Ficción", rating = 4.9, duration = "2h 49m",
            synopsis = "Exploradores viajan a través de un agujero de gusano para salvar a la humanidad.",
            price = 16.5, showtimes = "15:00, 18:30, 22:15"),
        MovieDto(title = "The Dark Knight", genre = "Acción", rating = 4.9, duration = "2h 32m",
            synopsis = "Batman se enfrenta al Guasón, quien busca sumir a Ciudad Gótica en el caos.",
            price = 14.0, showtimes = "16:00, 19:15, 22:00"),
        MovieDto(title = "Spider-Man: Across the Spider-Verse", genre = "Animación", rating = 4.7, duration = "2h 20m",
            synopsis = "Miles Morales es catapultado a través del Multiverso.",
            price = 13.5, showtimes = "13:00, 15:45, 18:30"),
        MovieDto(title = "Oppenheimer", genre = "Drama", rating = 4.6, duration = "3h 00m",
            synopsis = "La historia de J. Robert Oppenheimer y el desarrollo de la bomba atómica.",
            price = 17.0, showtimes = "14:00, 17:30, 21:00"),
        MovieDto(title = "Avatar: El Camino del Agua", genre = "Aventura", rating = 4.5, duration = "3h 12m",
            synopsis = "Jake Sully protege a su familia en Pandora ante una nueva amenaza.",
            price = 18.0, showtimes = "15:30, 19:00, 22:30")
    )
}

// ============================================================================
// ARCHIVO ORIGINAL: CineViewModel.kt
// ============================================================================

// ============================================================================
// ESTADOS DE UI
// ============================================================================

sealed interface MoviesUiState {
    object Loading : MoviesUiState
    object Empty : MoviesUiState
    data class Success(val movies: List<MovieEntity>) : MoviesUiState
    data class Error(val message: String) : MoviesUiState
}

sealed interface TmdbState {
    object Idle : TmdbState
    object Loading : TmdbState
    object NotFound : TmdbState
    data class Found(val movie: TmdbMovie) : TmdbState
    data class Error(val message: String) : TmdbState
}

data class CinemaStats(
    val totalMovies: Int = 0,
    val activeBookings: Int = 0,
    val canceledBookings: Int = 0,
    val totalTicketsSold: Int = 0,
    val totalRevenue: Double = 0.0
)

// ============================================================================
// VIEWMODEL
// ============================================================================

@OptIn(ExperimentalCoroutinesApi::class)
class CineViewModel(
    private val repository: CineRepository,
    private val session: SessionStore
) : ViewModel() {

    // ---------- Sesión ----------
    private val _currentUser = MutableStateFlow<UserEntity?>(null)
    val currentUser: StateFlow<UserEntity?> = _currentUser.asStateFlow()

    private val _sessionReady = MutableStateFlow(false)
    val sessionReady: StateFlow<Boolean> = _sessionReady.asStateFlow()

    private val _loginError = MutableStateFlow<String?>(null)
    val loginError: StateFlow<String?> = _loginError.asStateFlow()

    // ---------- Banderas de robustez ----------
    private val _syncing = MutableStateFlow(false)
    private val _syncError = MutableStateFlow<String?>(null)

    private val _isSubmitting = MutableStateFlow(false)
    val isSubmitting: StateFlow<Boolean> = _isSubmitting.asStateFlow()

    // Mensajes de una sola vez para el Snackbar
    private val _messages = MutableSharedFlow<String>(extraBufferCapacity = 8)
    val messages: SharedFlow<String> = _messages.asSharedFlow()

    // ---------- Datos ----------
    val movies: StateFlow<List<MovieEntity>> = repository.allMovies
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), emptyList())

    val moviesState: StateFlow<MoviesUiState> =
        combine(repository.allMovies, _syncing, _syncError) { list, syncing, error ->
            when {
                list.isNotEmpty() -> MoviesUiState.Success(list)
                syncing -> MoviesUiState.Loading
                error != null -> MoviesUiState.Error(error)
                else -> MoviesUiState.Empty
            }
        }.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), MoviesUiState.Loading)

    // Dependen del usuario activo: al cambiar de usuario el flujo se reinicia
    val bookings: StateFlow<List<BookingEntity>> = _currentUser
        .flatMapLatest { user ->
            if (user == null) flowOf(emptyList()) else repository.bookingsFor(user.id)
        }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), emptyList())

    val favoriteIds: StateFlow<Set<Int>> = _currentUser
        .flatMapLatest { user ->
            if (user == null) flowOf(emptyList()) else repository.favoriteIdsFor(user.id)
        }
        .map { it.toSet() }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), emptySet())

    val stats: StateFlow<CinemaStats> = combine(movies, bookings) { movieList, bookingList ->
        val (active, canceled) = bookingList.partition { it.status == "Activa" }
        CinemaStats(
            totalMovies = movieList.size,
            activeBookings = active.size,
            canceledBookings = canceled.size,
            totalTicketsSold = active.sumOf { it.ticketCount },
            totalRevenue = active.sumOf { it.totalPrice }
        )
    }.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), CinemaStats())

    // ---------- Sensor: recomendación ----------
    private val _recommendation = MutableStateFlow<MovieEntity?>(null)
    val recommendation: StateFlow<MovieEntity?> = _recommendation.asStateFlow()

    // ---------- API 2: TMDB ----------
    private val _tmdbState = MutableStateFlow<TmdbState>(TmdbState.Idle)
    val tmdbState: StateFlow<TmdbState> = _tmdbState.asStateFlow()
    private var tmdbJob: Job? = null

    init {
        viewModelScope.launch {
            repository.seedUsersIfEmpty()
            val savedId = session.userId
            if (savedId != -1) _currentUser.value = repository.getUser(savedId)
            _sessionReady.value = true
        }
        refreshMovies()
    }

    // ============================== Sesión ==============================

    fun login(username: String, password: String) {
        if (_isSubmitting.value) return
        if (username.isBlank() || password.isBlank()) {
            _loginError.value = "Ingresa usuario y contraseña."
            return
        }
        _isSubmitting.value = true
        viewModelScope.launch {
            val user = repository.login(username.trim(), password)
            if (user == null) {
                _loginError.value = "Usuario o contraseña incorrectos."
            } else {
                session.userId = user.id
                _loginError.value = null
                _currentUser.value = user
            }
            _isSubmitting.value = false
        }
    }

    fun clearLoginError() {
        _loginError.value = null
    }

    fun logout() {
        session.clear()
        // Limpiar todo estado personal para que el siguiente usuario no vea nada del anterior
        _recommendation.value = null
        _tmdbState.value = TmdbState.Idle
        _currentUser.value = null
    }

    // ============================== Películas (API 1 + Room) ==============================

    fun refreshMovies() {
        if (_syncing.value) return
        _syncing.value = true
        _syncError.value = null
        viewModelScope.launch {
            repository.refreshMovies().onFailure { e ->
                val msg = e.toUserMessage()
                _syncError.value = msg
                if (moviesState.value is MoviesUiState.Success) {
                    _messages.tryEmit("No se pudo sincronizar: $msg Mostrando datos guardados.")
                }
            }
            _syncing.value = false
        }
    }

    fun seedSampleMovies() {
        launchSubmit("Películas de ejemplo cargadas") { repository.seedSampleMovies() }
    }

    fun addMovie(
        title: String, genre: String, rating: Double, duration: String,
        synopsis: String, price: Double, showtimes: String, photoPath: String?,
        onDone: () -> Unit
    ) {
        launchSubmit("Película registrada", onDone) {
            repository.createMovie(title, genre, rating, duration, synopsis, price, showtimes, photoPath)
        }
    }

    fun updateMovie(movie: MovieEntity, onDone: () -> Unit) {
        launchSubmit("Película actualizada", onDone) { repository.updateMovie(movie) }
    }

    fun deleteMovie(movie: MovieEntity) {
        launchSubmit("Película eliminada") { repository.deleteMovie(movie) }
    }

    // ============================== Favoritos / Reservas (por usuario) ==============================

    fun toggleFavorite(movie: MovieEntity) {
        val user = _currentUser.value ?: return
        viewModelScope.launch {
            repository.setFavorite(user.id, movie.id, movie.id !in favoriteIds.value)
        }
    }

    fun createBooking(
        movie: MovieEntity, customerName: String, showtime: String,
        ticketCount: Int, isVip: Boolean, totalPrice: Double, onDone: () -> Unit
    ) {
        val user = _currentUser.value ?: return
        launchSubmit("Reserva guardada", onDone) {
            runCatching {
                repository.insertBooking(
                    BookingEntity(
                        movieId = movie.id,
                        userId = user.id,
                        movieTitle = movie.title,
                        customerName = customerName,
                        showtime = showtime,
                        ticketCount = ticketCount,
                        isVip = isVip,
                        totalPrice = totalPrice,
                        status = "Activa"
                    )
                )
            }
        }
    }

    fun toggleBookingStatus(booking: BookingEntity) {
        val newStatus = if (booking.status == "Activa") "Cancelada" else "Activa"
        viewModelScope.launch { repository.updateBooking(booking.copy(status = newStatus)) }
    }

    fun deleteBooking(booking: BookingEntity) {
        viewModelScope.launch { repository.deleteBooking(booking) }
    }

    // ============================== Sensor ==============================

    /** Elige una película al azar entre los candidatos, priorizando las que el usuario aún no reservó. */
    fun recommendFrom(candidates: List<MovieEntity>) {
        if (candidates.isEmpty()) {
            _messages.tryEmit("No hay películas para recomendar con el filtro actual.")
            return
        }
        val booked = bookings.value.filter { it.status == "Activa" }.map { it.movieId }.toSet()
        val notBooked = candidates.filter { it.id !in booked }.ifEmpty { candidates }
        val pool = notBooked.filter { it.rating >= 4.5 }.ifEmpty { notBooked }
        val currentId = _recommendation.value?.id
        _recommendation.value = pool.filter { it.id != currentId }.ifEmpty { pool }.random()
    }

    fun dismissRecommendation() {
        _recommendation.value = null
    }

    // ============================== TMDB ==============================

    fun loadTmdb(title: String) {
        tmdbJob?.cancel()
        _tmdbState.value = TmdbState.Loading
        tmdbJob = viewModelScope.launch {
            repository.searchTmdb(title).fold(
                onSuccess = {
                    _tmdbState.value = if (it == null) TmdbState.NotFound else TmdbState.Found(it)
                },
                onFailure = { _tmdbState.value = TmdbState.Error(it.toUserMessage()) }
            )
        }
    }

    // ============================== Utilidades ==============================

    /** Evita envíos duplicados: mientras una operación está en curso, ignora nuevas. */
    private fun launchSubmit(
        successMessage: String? = null,
        onSuccess: () -> Unit = {},
        block: suspend () -> Result<Unit>
    ) {
        if (_isSubmitting.value) return
        _isSubmitting.value = true
        viewModelScope.launch {
            block()
                .onSuccess {
                    successMessage?.let { _messages.tryEmit(it) }
                    onSuccess()
                }
                .onFailure { _messages.tryEmit(it.toUserMessage()) }
            _isSubmitting.value = false
        }
    }
}

class CineViewModelFactory(
    private val repository: CineRepository,
    private val session: SessionStore
) : ViewModelProvider.Factory {
    @Suppress("UNCHECKED_CAST")
    override fun <T : ViewModel> create(modelClass: Class<T>): T {
        if (modelClass.isAssignableFrom(CineViewModel::class.java)) {
            return CineViewModel(repository, session) as T
        }
        throw IllegalArgumentException("Unknown ViewModel class")
    }
}

// ============================================================================
// ARCHIVO ORIGINAL: Device.kt
// ============================================================================

// ============================================================================
// SENSOR: ACELERÓMETRO ("agita para recibir una recomendación")
// ============================================================================

@Composable
fun rememberHasAccelerometer(): Boolean {
    val context = LocalContext.current
    return remember {
        val sm = context.getSystemService(Context.SENSOR_SERVICE) as? SensorManager
        sm?.getDefaultSensor(Sensor.TYPE_ACCELEROMETER) != null
    }
}

/**
 * Detecta una sacudida del teléfono.
 * - Comprueba disponibilidad con getDefaultSensor (si no existe, no hace nada).
 * - Registra el listener en ON_RESUME y lo libera en ON_PAUSE / al salir de la pantalla.
 * - Antirrebote de 1.2 s para no disparar varias veces con una sola sacudida.
 */
@Composable
fun ShakeEffect(enabled: Boolean = true, onShake: () -> Unit) {
    val context = LocalContext.current
    val lifecycleOwner = LocalLifecycleOwner.current
    val currentOnShake by rememberUpdatedState(onShake)

    DisposableEffect(lifecycleOwner, enabled) {
        val sensorManager = context.getSystemService(Context.SENSOR_SERVICE) as? SensorManager
        val accelerometer = sensorManager?.getDefaultSensor(Sensor.TYPE_ACCELEROMETER)

        if (!enabled || sensorManager == null || accelerometer == null) {
            return@DisposableEffect onDispose { }
        }

        var lastShake = 0L
        val listener = object : SensorEventListener {
            override fun onSensorChanged(event: SensorEvent) {
                val gX = event.values[0] / SensorManager.GRAVITY_EARTH
                val gY = event.values[1] / SensorManager.GRAVITY_EARTH
                val gZ = event.values[2] / SensorManager.GRAVITY_EARTH
                val gForce = sqrt(gX * gX + gY * gY + gZ * gZ)
                val now = SystemClock.elapsedRealtime()
                if (gForce > 2.7f && now - lastShake > 1200) {
                    lastShake = now
                    currentOnShake()
                }
            }

            override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) = Unit
        }

        val observer = LifecycleEventObserver { _, event ->
            when (event) {
                Lifecycle.Event.ON_RESUME ->
                    sensorManager.registerListener(listener, accelerometer, SensorManager.SENSOR_DELAY_UI)
                Lifecycle.Event.ON_PAUSE -> sensorManager.unregisterListener(listener)
                else -> Unit
            }
        }
        lifecycleOwner.lifecycle.addObserver(observer)

        onDispose {
            lifecycleOwner.lifecycle.removeObserver(observer)
            sensorManager.unregisterListener(listener)
        }
    }
}

// ============================================================================
// CÁMARA: foto persistente asociada a una película
// ============================================================================

object PhotoUtils {
    fun createImageFile(context: Context): File {
        val dir = File(context.filesDir, "movie_photos").apply { mkdirs() }
        return File(dir, "movie_${System.currentTimeMillis()}.jpg")
    }

    fun uriFor(context: Context, file: File): Uri =
        FileProvider.getUriForFile(context, "${context.packageName}.fileprovider", file)
}

/**
 * Sección de foto para el formulario de película.
 * Maneja: permiso denegado (con acceso a Ajustes), cámara no disponible y foto cancelada.
 * La foto queda en filesDir (persistente); el path se guarda en Room.
 */
@Composable
fun MoviePhotoSection(
    photoPath: String?,
    onPhotoChanged: (String?) -> Unit
) {
    val context = LocalContext.current
    var pendingPath by rememberSaveable { mutableStateOf<String?>(null) }
    var message by remember { mutableStateOf<String?>(null) }
    var permissionDenied by remember { mutableStateOf(false) }

    val takePicture = rememberLauncherForActivityResult(ActivityResultContracts.TakePicture()) { success ->
        val file = pendingPath?.let { File(it) }
        if (success && file != null && file.exists() && file.length() > 0) {
            onPhotoChanged(file.absolutePath)
            message = null
        } else {
            file?.delete()
            message = "No se guardó la foto."
        }
        pendingPath = null
    }

    fun launchCamera() {
        try {
            val file = PhotoUtils.createImageFile(context)
            pendingPath = file.absolutePath
            takePicture.launch(PhotoUtils.uriFor(context, file))
        } catch (e: ActivityNotFoundException) {
            message = "Este dispositivo no tiene una app de cámara disponible."
        } catch (e: Exception) {
            message = "No se pudo abrir la cámara."
        }
    }

    val permissionLauncher = rememberLauncherForActivityResult(ActivityResultContracts.RequestPermission()) { granted ->
        if (granted) {
            permissionDenied = false
            launchCamera()
        } else {
            permissionDenied = true
            message = "Permiso de cámara denegado."
        }
    }

    val photoFile = remember(photoPath) { photoPath?.let { File(it) }?.takeIf { it.exists() } }

    Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
        Text("Foto de la película", style = MaterialTheme.typography.titleMedium)

        if (photoFile != null) {
            AsyncImage(
                model = photoFile,
                contentDescription = "Foto de la película",
                contentScale = ContentScale.Crop,
                modifier = Modifier
                    .fillMaxWidth()
                    .height(180.dp)
                    .clip(RoundedCornerShape(12.dp))
            )
        } else if (photoPath != null) {
            Text("La foto guardada ya no está disponible.", style = MaterialTheme.typography.bodySmall)
        }

        Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
            OutlinedButton(onClick = {
                val granted = ContextCompat.checkSelfPermission(
                    context, Manifest.permission.CAMERA
                ) == PackageManager.PERMISSION_GRANTED
                if (granted) launchCamera() else permissionLauncher.launch(Manifest.permission.CAMERA)
            }) {
                Text(if (photoFile != null) "Retomar foto" else "Tomar foto")
            }
            if (photoPath != null) {
                TextButton(onClick = { onPhotoChanged(null) }) { Text("Quitar") }
            }
        }

        message?.let {
            Text(it, color = MaterialTheme.colorScheme.error, style = MaterialTheme.typography.bodySmall)
        }
        if (permissionDenied) {
            TextButton(onClick = {
                context.startActivity(
                    Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS).apply {
                        data = Uri.fromParts("package", context.packageName, null)
                    }
                )
            }) { Text("Abrir ajustes para dar permiso") }
        }
    }
}

// ============================================================================
// ARCHIVO ORIGINAL: Components.kt
// ============================================================================

// ============================================================================
// ESTADOS REUTILIZABLES: carga, error con reintento, vacío
// ============================================================================

@Composable
fun LoadingView(message: String, modifier: Modifier = Modifier) {
    Column(
        modifier = modifier
            .fillMaxWidth()
            .padding(vertical = 32.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        CircularProgressIndicator()
        Spacer(modifier = Modifier.height(12.dp))
        Text(message, style = MaterialTheme.typography.bodyMedium)
    }
}

@Composable
fun ErrorView(message: String, onRetry: () -> Unit, modifier: Modifier = Modifier) {
    Column(
        modifier = modifier
            .fillMaxWidth()
            .padding(vertical = 32.dp, horizontal = 16.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(
            text = message,
            color = MaterialTheme.colorScheme.error,
            textAlign = TextAlign.Center,
            style = MaterialTheme.typography.bodyMedium
        )
        Spacer(modifier = Modifier.height(12.dp))
        Button(onClick = onRetry) { Text("Reintentar") }
    }
}

@Composable
fun EmptyView(
    message: String,
    modifier: Modifier = Modifier,
    actionLabel: String? = null,
    onAction: (() -> Unit)? = null
) {
    Column(
        modifier = modifier
            .fillMaxWidth()
            .padding(vertical = 32.dp, horizontal = 16.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(message, textAlign = TextAlign.Center, style = MaterialTheme.typography.bodyMedium)
        if (actionLabel != null && onAction != null) {
            Spacer(modifier = Modifier.height(12.dp))
            Button(onClick = onAction) { Text(actionLabel) }
        }
    }
}

// ============================================================================
// MOVIE CARD (con miniatura de la foto tomada con la cámara)
// ============================================================================

@Composable
fun MovieCard(
    movie: MovieEntity,
    isFavorite: Boolean,
    onMovieClick: (MovieEntity) -> Unit,
    onFavoriteToggle: (MovieEntity) -> Unit,
    onEditClick: ((MovieEntity) -> Unit)? = null,
    onDeleteClick: ((MovieEntity) -> Unit)? = null
) {
    val formattedPrice = String.format(Locale.US, "%.2f", movie.price)
    val photoFile = remember(movie.photoPath) {
        movie.photoPath?.let { File(it) }?.takeIf { it.exists() }
    }

    Card(
        modifier = Modifier
            .fillMaxWidth()
            .padding(vertical = 6.dp)
            .clickable { onMovieClick(movie) },
        colors = CardDefaults.cardColors(containerColor = MaterialTheme.colorScheme.surface)
    ) {
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .padding(16.dp),
            horizontalArrangement = Arrangement.SpaceBetween,
            verticalAlignment = Alignment.CenterVertically
        ) {
            if (photoFile != null) {
                AsyncImage(
                    model = photoFile,
                    contentDescription = "Foto de ${movie.title}",
                    contentScale = ContentScale.Crop,
                    modifier = Modifier
                        .size(width = 64.dp, height = 84.dp)
                        .clip(RoundedCornerShape(8.dp))
                )
                Spacer(modifier = Modifier.width(12.dp))
            }

            Column(modifier = Modifier.weight(1f)) {
                Text(
                    text = movie.title,
                    style = MaterialTheme.typography.titleMedium,
                    fontWeight = FontWeight.Bold,
                    color = MaterialTheme.colorScheme.onSurface
                )
                Spacer(modifier = Modifier.height(4.dp))
                Text(
                    text = "${movie.genre} • ${movie.duration} • \$$formattedPrice",
                    style = MaterialTheme.typography.bodySmall,
                    color = MaterialTheme.colorScheme.onSurface.copy(alpha = 0.75f)
                )
                Spacer(modifier = Modifier.height(4.dp))
                Row(verticalAlignment = Alignment.CenterVertically) {
                    Icon(
                        imageVector = Icons.Default.Star,
                        contentDescription = "Rating",
                        tint = MaterialTheme.colorScheme.primary,
                        modifier = Modifier.size(16.dp)
                    )
                    Spacer(modifier = Modifier.width(4.dp))
                    Text(
                        text = movie.rating.toString(),
                        style = MaterialTheme.typography.bodySmall,
                        fontWeight = FontWeight.Bold
                    )
                }
            }

            Row {
                IconButton(onClick = { onFavoriteToggle(movie) }) {
                    Icon(
                        imageVector = if (isFavorite) Icons.Default.Favorite else Icons.Default.FavoriteBorder,
                        contentDescription = "Favorito",
                        tint = if (isFavorite) MaterialTheme.colorScheme.primary else MaterialTheme.colorScheme.onSurface
                    )
                }
                if (onEditClick != null) {
                    IconButton(onClick = { onEditClick(movie) }) {
                        Icon(
                            imageVector = Icons.Default.Edit,
                            contentDescription = "Editar película",
                            tint = MaterialTheme.colorScheme.secondary
                        )
                    }
                }
                if (onDeleteClick != null) {
                    IconButton(onClick = { onDeleteClick(movie) }) {
                        Icon(
                            imageVector = Icons.Default.Delete,
                            contentDescription = "Eliminar película",
                            tint = Color(0xFFEF5350)
                        )
                    }
                }
            }
        }
    }
}

// ============================================================================
// ARCHIVO ORIGINAL: Screens.kt
// ============================================================================

// ============================================================================
// LOGIN
// ============================================================================

@Composable
fun LoginScreen(
    isSubmitting: Boolean,
    errorMessage: String?,
    onLogin: (String, String) -> Unit,
    onTyping: () -> Unit
) {
    var username by remember { mutableStateOf("") }
    var password by remember { mutableStateOf("") }

    Column(modifier = Modifier.fillMaxSize()) {
        HeaderBanner(title = "CineVerse", subtitle = "Inicia sesión para reservar tus entradas")

        Column(
            modifier = Modifier
                .padding(16.dp)
                .verticalScroll(rememberScrollState()),
            verticalArrangement = Arrangement.spacedBy(12.dp)
        ) {
            OutlinedTextField(
                value = username,
                onValueChange = { username = it; onTyping() },
                label = { Text("Usuario") },
                modifier = Modifier.fillMaxWidth(),
                singleLine = true
            )
            OutlinedTextField(
                value = password,
                onValueChange = { password = it; onTyping() },
                label = { Text("Contraseña") },
                visualTransformation = PasswordVisualTransformation(),
                keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Password),
                modifier = Modifier.fillMaxWidth(),
                singleLine = true
            )

            if (errorMessage != null) {
                Text(
                    text = errorMessage,
                    color = MaterialTheme.colorScheme.error,
                    style = MaterialTheme.typography.bodySmall
                )
            }

            Button(
                onClick = { onLogin(username, password) },
                enabled = !isSubmitting,
                modifier = Modifier.fillMaxWidth()
            ) {
                Text(if (isSubmitting) "Ingresando..." else "Iniciar sesión")
            }

            Text(
                text = "Usuarios de prueba: cliente1 / 1234  ·  cliente2 / 1234",
                style = MaterialTheme.typography.bodySmall
            )
        }
    }
}

// ============================================================================
// INICIO (cartelera remota + sensor)
// ============================================================================

@Composable
fun HomeScreen(
    userName: String,
    moviesState: MoviesUiState,
    favoriteIds: Set<Int>,
    isSubmitting: Boolean,
    recommendation: MovieEntity?,
    onMovieSelect: (MovieEntity) -> Unit,
    onFavoriteToggle: (MovieEntity) -> Unit,
    onAddMovieClick: () -> Unit,
    onEditMovieClick: (MovieEntity) -> Unit,
    onDeleteMovie: (MovieEntity) -> Unit,
    onRetry: () -> Unit,
    onRefresh: () -> Unit,
    onSeedSample: () -> Unit,
    onNavigateToFavorites: () -> Unit,
    onNavigateToBookings: () -> Unit,
    onNavigateToStats: () -> Unit,
    onLogout: () -> Unit,
    onShake: (List<MovieEntity>) -> Unit,
    onDismissRecommendation: () -> Unit,
    onBookRecommendation: (MovieEntity) -> Unit
) {
    var searchQuery by remember { mutableStateOf("") }
    var movieToDelete by remember { mutableStateOf<MovieEntity?>(null) }

    val allMovies = (moviesState as? MoviesUiState.Success)?.movies.orEmpty()
    val filteredMovies = remember(searchQuery, allMovies) {
        allMovies.filter {
            it.title.contains(searchQuery, ignoreCase = true) ||
                    it.genre.contains(searchQuery, ignoreCase = true)
        }
    }

    // Sensor: agitar el teléfono -> recomendación (respeta la búsqueda actual)
    val hasAccelerometer = rememberHasAccelerometer()
    ShakeEffect(
        enabled = recommendation == null && movieToDelete == null,
        onShake = { onShake(filteredMovies) }
    )

    Scaffold(
        floatingActionButton = {
            FloatingActionButton(
                onClick = onAddMovieClick,
                containerColor = MaterialTheme.colorScheme.primary
            ) {
                Icon(Icons.Default.Add, contentDescription = "Nueva Película")
            }
        }
    ) { innerPadding ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(innerPadding)
        ) {
            HeaderBanner(title = "CineVerse", subtitle = "Hola, $userName")

            Column(modifier = Modifier.padding(16.dp)) {
                OutlinedTextField(
                    value = searchQuery,
                    onValueChange = { searchQuery = it },
                    label = { Text("Buscar película o género...") },
                    modifier = Modifier.fillMaxWidth(),
                    singleLine = true
                )

                Spacer(modifier = Modifier.height(8.dp))

                Row(
                    modifier = Modifier.fillMaxWidth(),
                    horizontalArrangement = Arrangement.spacedBy(6.dp)
                ) {
                    Button(
                        onClick = onNavigateToBookings,
                        modifier = Modifier.weight(1f),
                        contentPadding = PaddingValues(horizontal = 8.dp)
                    ) { Text("Reservas", maxLines = 1) }
                    OutlinedButton(
                        onClick = onNavigateToFavorites,
                        modifier = Modifier.weight(1f),
                        contentPadding = PaddingValues(horizontal = 8.dp)
                    ) { Text("Favoritos", maxLines = 1) }
                    OutlinedButton(
                        onClick = onNavigateToStats,
                        modifier = Modifier.weight(1f),
                        contentPadding = PaddingValues(horizontal = 8.dp)
                    ) { Text("Stats", maxLines = 1) }
                }

                Row(
                    modifier = Modifier.fillMaxWidth(),
                    horizontalArrangement = Arrangement.SpaceBetween,
                    verticalAlignment = Alignment.CenterVertically
                ) {
                    TextButton(onClick = onRefresh) { Text("Actualizar") }
                    if (hasAccelerometer) {
                        Text(
                            text = "Agita el teléfono para una recomendación",
                            style = MaterialTheme.typography.bodySmall,
                            modifier = Modifier.weight(1f).padding(horizontal = 4.dp)
                        )
                    } else {
                        TextButton(onClick = { onShake(filteredMovies) }) { Text("Sugerir película") }
                    }
                    TextButton(onClick = onLogout) { Text("Salir") }
                }

                when (moviesState) {
                    MoviesUiState.Loading -> LoadingView("Cargando cartelera...")
                    is MoviesUiState.Error -> ErrorView(moviesState.message, onRetry)
                    MoviesUiState.Empty -> EmptyView(
                        message = "No hay películas en la cartelera.",
                        actionLabel = "Cargar películas de ejemplo",
                        onAction = onSeedSample
                    )
                    is MoviesUiState.Success -> {
                        if (filteredMovies.isEmpty()) {
                            EmptyView("No se encontraron películas con \"$searchQuery\".")
                        } else {
                            LazyColumn(modifier = Modifier.fillMaxSize()) {
                                items(filteredMovies, key = { it.id }) { movie ->
                                    MovieCard(
                                        movie = movie,
                                        isFavorite = movie.id in favoriteIds,
                                        onMovieClick = onMovieSelect,
                                        onFavoriteToggle = onFavoriteToggle,
                                        onEditClick = onEditMovieClick,
                                        onDeleteClick = { movieToDelete = it }
                                    )
                                }
                            }
                        }
                    }
                }
            }
        }
    }

    // Confirmación antes de borrar (el DELETE es remoto)
    movieToDelete?.let { movie ->
        AlertDialog(
            onDismissRequest = { movieToDelete = null },
            title = { Text("Eliminar película") },
            text = { Text("¿Eliminar \"${movie.title}\" del servidor? También se borrarán sus reservas.") },
            confirmButton = {
                Button(
                    enabled = !isSubmitting,
                    onClick = {
                        onDeleteMovie(movie)
                        movieToDelete = null
                    }
                ) { Text("Eliminar") }
            },
            dismissButton = { TextButton(onClick = { movieToDelete = null }) { Text("Cancelar") } }
        )
    }

    // Resultado del sensor
    recommendation?.let { movie ->
        AlertDialog(
            onDismissRequest = onDismissRecommendation,
            title = { Text("Te recomendamos") },
            text = {
                Column {
                    Text(movie.title, style = MaterialTheme.typography.titleMedium, fontWeight = FontWeight.Bold)
                    Text("${movie.genre} • ${movie.duration}", style = MaterialTheme.typography.bodyMedium)
                    Text("Calificación: ${movie.rating}", style = MaterialTheme.typography.bodyMedium)
                    Spacer(modifier = Modifier.height(6.dp))
                    Text(movie.synopsis, style = MaterialTheme.typography.bodySmall)
                }
            },
            confirmButton = {
                Button(onClick = { onBookRecommendation(movie) }) { Text("Reservar") }
            },
            dismissButton = {
                TextButton(onClick = onDismissRecommendation) { Text("Cerrar") }
            }
        )
    }
}

// ============================================================================
// FORMULARIO DE PELÍCULA (POST / PUT remotos + cámara)
// ============================================================================

@Composable
fun MovieFormScreen(
    existingMovie: MovieEntity?,
    isSubmitting: Boolean,
    onSaveNew: (String, String, Double, String, String, Double, String, String?) -> Unit,
    onUpdateExisting: (MovieEntity) -> Unit,
    onCancel: () -> Unit
) {
    val isEditing = existingMovie != null

    var title by remember { mutableStateOf(existingMovie?.title ?: "") }
    var genre by remember { mutableStateOf(existingMovie?.genre ?: "") }
    var duration by remember { mutableStateOf(existingMovie?.duration ?: "") }
    var ratingText by remember { mutableStateOf(existingMovie?.rating?.toString() ?: "4.5") }
    var priceText by remember { mutableStateOf(existingMovie?.price?.toString() ?: "") }
    var showtimes by remember { mutableStateOf(existingMovie?.showtimes ?: "15:00, 18:30, 21:00") }
    var synopsis by remember { mutableStateOf(existingMovie?.synopsis ?: "") }
    var photoPath by rememberSaveable { mutableStateOf(existingMovie?.photoPath) }
    var errorMessage by remember { mutableStateOf<String?>(null) }

    Column(modifier = Modifier.fillMaxSize()) {
        HeaderBanner(
            title = if (isEditing) "Editar Película" else "Registrar Película",
            subtitle = "Se guarda en el servidor y en Room"
        )

        Column(
            modifier = Modifier
                .padding(16.dp)
                .verticalScroll(rememberScrollState()),
            verticalArrangement = Arrangement.spacedBy(10.dp)
        ) {
            OutlinedTextField(
                value = title, onValueChange = { title = it },
                label = { Text("Título de la película *") },
                modifier = Modifier.fillMaxWidth(), singleLine = true
            )
            OutlinedTextField(
                value = genre, onValueChange = { genre = it },
                label = { Text("Género (ej. Acción, Drama) *") },
                modifier = Modifier.fillMaxWidth(), singleLine = true
            )
            Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                OutlinedTextField(
                    value = duration, onValueChange = { duration = it },
                    label = { Text("Duración (ej. 2h 15m) *") },
                    modifier = Modifier.weight(1f), singleLine = true
                )
                OutlinedTextField(
                    value = ratingText, onValueChange = { ratingText = it },
                    label = { Text("Calificación (0-5)") },
                    keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Decimal),
                    modifier = Modifier.weight(1f), singleLine = true
                )
            }
            OutlinedTextField(
                value = priceText, onValueChange = { priceText = it },
                label = { Text("Precio del boleto (\$) *") },
                keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Decimal),
                modifier = Modifier.fillMaxWidth(), singleLine = true
            )
            OutlinedTextField(
                value = showtimes, onValueChange = { showtimes = it },
                label = { Text("Horarios (separados por coma) *") },
                modifier = Modifier.fillMaxWidth(), singleLine = true
            )
            OutlinedTextField(
                value = synopsis, onValueChange = { synopsis = it },
                label = { Text("Sinopsis *") },
                modifier = Modifier.fillMaxWidth(), minLines = 3
            )

            MoviePhotoSection(photoPath = photoPath, onPhotoChanged = { photoPath = it })

            if (errorMessage != null) {
                Text(
                    text = errorMessage!!,
                    color = MaterialTheme.colorScheme.error,
                    style = MaterialTheme.typography.bodySmall
                )
            }

            Spacer(modifier = Modifier.height(8.dp))

            Button(
                enabled = !isSubmitting,
                onClick = {
                    val price = priceText.replace(',', '.').toDoubleOrNull()
                    val rating = ratingText.replace(',', '.').toDoubleOrNull()

                    when {
                        title.isBlank() || genre.isBlank() || duration.isBlank() ||
                                synopsis.isBlank() || showtimes.isBlank() -> {
                            errorMessage = "Todos los campos marcados con * son obligatorios."
                        }
                        price == null || price <= 0.0 -> {
                            errorMessage = "Ingresa un precio válido mayor a 0."
                        }
                        rating == null || rating !in 0.0..5.0 -> {
                            errorMessage = "La calificación debe estar entre 0.0 y 5.0."
                        }
                        else -> {
                            errorMessage = null
                            if (existingMovie != null) {
                                onUpdateExisting(
                                    existingMovie.copy(
                                        title = title.trim(),
                                        genre = genre.trim(),
                                        duration = duration.trim(),
                                        rating = rating,
                                        price = price,
                                        showtimes = showtimes.trim(),
                                        synopsis = synopsis.trim(),
                                        photoPath = photoPath
                                    )
                                )
                            } else {
                                onSaveNew(
                                    title.trim(), genre.trim(), rating, duration.trim(),
                                    synopsis.trim(), price, showtimes.trim(), photoPath
                                )
                            }
                        }
                    }
                },
                modifier = Modifier.fillMaxWidth()
            ) {
                Text(
                    when {
                        isSubmitting -> "Guardando..."
                        isEditing -> "Guardar Cambios"
                        else -> "Registrar en Cartelera"
                    }
                )
            }

            OutlinedButton(onClick = onCancel, modifier = Modifier.fillMaxWidth()) {
                Text("Cancelar")
            }
        }
    }
}

// ============================================================================
// RESERVA (con información de TMDB)
// ============================================================================

@Composable
private fun TmdbInfoCard(state: TmdbState, onRetry: () -> Unit) {
    Card(
        modifier = Modifier.fillMaxWidth(),
        colors = CardDefaults.cardColors(containerColor = MaterialTheme.colorScheme.surface)
    ) {
        Column(modifier = Modifier.padding(12.dp)) {
            Text("Información de TMDB", style = MaterialTheme.typography.titleMedium)
            Spacer(modifier = Modifier.height(6.dp))
            when (state) {
                TmdbState.Idle, TmdbState.Loading -> Row(verticalAlignment = Alignment.CenterVertically) {
                    CircularProgressIndicator(modifier = Modifier.size(20.dp), strokeWidth = 2.dp)
                    Spacer(modifier = Modifier.width(8.dp))
                    Text("Consultando TMDB...", style = MaterialTheme.typography.bodySmall)
                }
                TmdbState.NotFound -> Text(
                    "TMDB no tiene información adicional para esta película.",
                    style = MaterialTheme.typography.bodySmall
                )
                is TmdbState.Error -> Column {
                    Text(state.message, color = MaterialTheme.colorScheme.error, style = MaterialTheme.typography.bodySmall)
                    TextButton(onClick = onRetry) { Text("Reintentar") }
                }
                is TmdbState.Found -> Row {
                    val posterUrl = state.movie.posterUrl
                    if (posterUrl != null) {
                        AsyncImage(
                            model = posterUrl,
                            contentDescription = "Póster oficial",
                            contentScale = ContentScale.Crop,
                            modifier = Modifier
                                .size(width = 90.dp, height = 135.dp)
                                .clip(RoundedCornerShape(8.dp))
                        )
                        Spacer(modifier = Modifier.width(12.dp))
                    }
                    Column {
                        state.movie.voteAverage?.let {
                            Text(
                                "Calificación TMDB: ${String.format(Locale.US, "%.1f", it)}/10",
                                style = MaterialTheme.typography.bodyMedium,
                                fontWeight = FontWeight.Bold
                            )
                        }
                        state.movie.releaseDate?.takeIf { it.isNotBlank() }?.let {
                            Text("Estreno: $it", style = MaterialTheme.typography.bodySmall)
                        }
                        state.movie.overview?.takeIf { it.isNotBlank() }?.let {
                            Spacer(modifier = Modifier.height(4.dp))
                            Text(it, style = MaterialTheme.typography.bodySmall, maxLines = 5)
                        }
                    }
                }
            }
        }
    }
}

@Composable
fun BookingScreen(
    movie: MovieEntity,
    defaultCustomerName: String,
    tmdbState: TmdbState,
    isSubmitting: Boolean,
    onLoadTmdb: (String) -> Unit,
    onConfirmBooking: (MovieEntity, String, String, Int, Boolean, Double) -> Unit,
    onBack: () -> Unit
) {
    LaunchedEffect(movie.id) { onLoadTmdb(movie.title) }

    val showtimesList = remember(movie) { movie.getShowtimesList() }
    var customerName by remember { mutableStateOf(defaultCustomerName) }
    var selectedShowtime by remember { mutableStateOf(showtimesList.firstOrNull() ?: "18:00") }
    var ticketCount by remember { mutableIntStateOf(1) }
    var isVip by remember { mutableStateOf(false) }
    var errorMessage by remember { mutableStateOf<String?>(null) }

    val vipSurcharge = if (isVip) 5.0 else 0.0
    val totalPrice = (movie.price + vipSurcharge) * ticketCount
    val formattedTotal = String.format(Locale.US, "%.2f", totalPrice)

    Column(modifier = Modifier.fillMaxSize()) {
        HeaderBanner(title = "Reservar Entradas", subtitle = movie.title)

        Column(
            modifier = Modifier
                .padding(16.dp)
                .fillMaxSize()
                .verticalScroll(rememberScrollState()),
            verticalArrangement = Arrangement.SpaceBetween
        ) {
            Column {
                TmdbInfoCard(state = tmdbState, onRetry = { onLoadTmdb(movie.title) })

                Spacer(modifier = Modifier.height(14.dp))

                Text(text = "Sinopsis", style = MaterialTheme.typography.titleMedium)
                Text(text = movie.synopsis, style = MaterialTheme.typography.bodyMedium)

                Spacer(modifier = Modifier.height(14.dp))

                OutlinedTextField(
                    value = customerName,
                    onValueChange = { customerName = it },
                    label = { Text("Nombre del cliente *") },
                    modifier = Modifier.fillMaxWidth(),
                    singleLine = true
                )

                Spacer(modifier = Modifier.height(14.dp))

                Text(text = "Selecciona Horario", style = MaterialTheme.typography.titleMedium)
                Spacer(modifier = Modifier.height(6.dp))

                LazyRow(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                    items(showtimesList) { time ->
                        FilterChip(
                            selected = (selectedShowtime == time),
                            onClick = { selectedShowtime = time },
                            label = { Text(time) }
                        )
                    }
                }

                Spacer(modifier = Modifier.height(14.dp))

                Text(text = "Cantidad de Boletos", style = MaterialTheme.typography.titleMedium)
                Row(
                    verticalAlignment = Alignment.CenterVertically,
                    horizontalArrangement = Arrangement.spacedBy(16.dp)
                ) {
                    Button(
                        onClick = { if (ticketCount > 1) ticketCount-- },
                        enabled = ticketCount > 1
                    ) { Text("-") }

                    Text(text = ticketCount.toString(), style = MaterialTheme.typography.titleLarge)

                    Button(
                        onClick = { if (ticketCount < 10) ticketCount++ },
                        enabled = ticketCount < 10
                    ) { Text("+") }
                }

                Spacer(modifier = Modifier.height(12.dp))

                Row(
                    verticalAlignment = Alignment.CenterVertically,
                    horizontalArrangement = Arrangement.SpaceBetween,
                    modifier = Modifier.fillMaxWidth()
                ) {
                    Text("Experiencia VIP (+ \$5.00/boleto)")
                    Switch(checked = isVip, onCheckedChange = { isVip = it })
                }

                if (errorMessage != null) {
                    Text(
                        text = errorMessage!!,
                        color = MaterialTheme.colorScheme.error,
                        style = MaterialTheme.typography.bodySmall
                    )
                }
            }

            Spacer(modifier = Modifier.height(16.dp))

            Card(
                modifier = Modifier.fillMaxWidth(),
                colors = CardDefaults.cardColors(containerColor = MaterialTheme.colorScheme.surface)
            ) {
                Column(modifier = Modifier.padding(16.dp)) {
                    Text(
                        text = "Total a pagar: \$$formattedTotal",
                        style = MaterialTheme.typography.titleLarge,
                        color = MaterialTheme.colorScheme.primary
                    )
                    Spacer(modifier = Modifier.height(8.dp))
                    Button(
                        enabled = !isSubmitting,
                        onClick = {
                            if (customerName.isBlank()) {
                                errorMessage = "Por favor ingresa el nombre del cliente."
                            } else {
                                errorMessage = null
                                onConfirmBooking(
                                    movie, customerName.trim(), selectedShowtime,
                                    ticketCount, isVip, totalPrice
                                )
                            }
                        },
                        modifier = Modifier.fillMaxWidth()
                    ) {
                        Text(if (isSubmitting) "Guardando..." else "Confirmar y Guardar Reserva")
                    }
                    Spacer(modifier = Modifier.height(6.dp))
                    OutlinedButton(onClick = onBack, modifier = Modifier.fillMaxWidth()) {
                        Text("Volver")
                    }
                }
            }
        }
    }
}

// ============================================================================
// FAVORITOS (por usuario)
// ============================================================================

@Composable
fun FavoritesScreen(
    favoriteMovies: List<MovieEntity>,
    onMovieSelect: (MovieEntity) -> Unit,
    onFavoriteToggle: (MovieEntity) -> Unit,
    onBack: () -> Unit
) {
    Column(modifier = Modifier.fillMaxSize()) {
        HeaderBanner(title = "Mis Favoritos", subtitle = "Guardados localmente para tu usuario")

        Column(modifier = Modifier.padding(16.dp)) {
            Button(onClick = onBack, modifier = Modifier.fillMaxWidth()) {
                Text("Volver a la cartelera")
            }

            Spacer(modifier = Modifier.height(16.dp))

            if (favoriteMovies.isEmpty()) {
                EmptyView("No tienes películas marcadas como favoritas.")
            } else {
                LazyColumn {
                    items(favoriteMovies, key = { it.id }) { movie ->
                        MovieCard(
                            movie = movie,
                            isFavorite = true,
                            onMovieClick = onMovieSelect,
                            onFavoriteToggle = onFavoriteToggle
                        )
                    }
                }
            }
        }
    }
}

// ============================================================================
// ARCHIVO ORIGINAL: LegacyUi.kt
// ============================================================================

// Piezas del corte 2 que se conservan sin cambios: tema, HeaderBanner, BookingCard,
// historial de reservas y estadísticas.

// ============================================================================
// TEMA MATERIAL 3
// ============================================================================

val DarkBackground = Color(0xFF121214)
val SurfaceDark = Color(0xFF1E1E24)
val PrimaryGold = Color(0xFFFFC107)
val SecondaryBlue = Color(0xFF2196F3)
val TextLight = Color(0xFFEEEEEE)
val TextGray = Color(0xFFAAAAAA)

val CineTypography = Typography(
    titleLarge = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Bold,
        fontSize = 22.sp,
        color = TextLight
    ),
    bodyMedium = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 14.sp,
        color = TextGray
    )
)

private val DarkColorScheme = darkColorScheme(
    primary = PrimaryGold,
    secondary = SecondaryBlue,
    background = DarkBackground,
    surface = SurfaceDark,
    onPrimary = DarkBackground,
    onBackground = TextLight,
    onSurface = TextLight
)

@Composable
fun CineVerseTheme(content: @Composable () -> Unit) {
    MaterialTheme(
        colorScheme = DarkColorScheme,
        typography = CineTypography,
        content = content
    )
}

// ============================================================================
// COMPONENTES
// ============================================================================

@Composable
fun HeaderBanner(title: String, subtitle: String) {
    Column(
        modifier = Modifier
            .fillMaxWidth()
            .background(MaterialTheme.colorScheme.surface)
            .padding(16.dp)
    ) {
        Text(
            text = title,
            style = MaterialTheme.typography.titleLarge,
            color = MaterialTheme.colorScheme.primary,
            fontWeight = FontWeight.Bold
        )
        Text(
            text = subtitle,
            style = MaterialTheme.typography.bodyMedium
        )
    }
}

@Composable
fun BookingCard(
    booking: BookingEntity,
    onToggleStatus: (BookingEntity) -> Unit,
    onDelete: (BookingEntity) -> Unit
) {
    val isActive = booking.status == "Activa"
    val formattedTotal = String.format(Locale.US, "%.2f", booking.totalPrice)

    Card(
        modifier = Modifier
            .fillMaxWidth()
            .padding(vertical = 6.dp),
        colors = CardDefaults.cardColors(containerColor = MaterialTheme.colorScheme.surface)
    ) {
        Column(modifier = Modifier.padding(16.dp)) {
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.SpaceBetween,
                verticalAlignment = Alignment.CenterVertically
            ) {
                Text(
                    text = booking.movieTitle,
                    style = MaterialTheme.typography.titleMedium,
                    fontWeight = FontWeight.Bold,
                    modifier = Modifier.weight(1f)
                )
                AssistChip(
                    onClick = { onToggleStatus(booking) },
                    label = {
                        Text(
                            text = booking.status,
                            color = if (isActive) Color(0xFF4CAF50) else Color(0xFFEF5350),
                            fontWeight = FontWeight.Bold
                        )
                    }
                )
            }
            Spacer(modifier = Modifier.height(4.dp))
            Text("Cliente: ${booking.customerName}", style = MaterialTheme.typography.bodyMedium)
            Text(
                text = "Función: ${booking.showtime} • ${booking.ticketCount} boleto(s) ${if (booking.isVip) "(VIP)" else "(Estándar)"}",
                style = MaterialTheme.typography.bodySmall
            )
            Spacer(modifier = Modifier.height(8.dp))
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.SpaceBetween,
                verticalAlignment = Alignment.CenterVertically
            ) {
                Text(
                    text = "Total: \$$formattedTotal",
                    style = MaterialTheme.typography.titleMedium,
                    color = MaterialTheme.colorScheme.primary,
                    fontWeight = FontWeight.Bold
                )
                Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                    OutlinedButton(onClick = { onToggleStatus(booking) }) {
                        Text(if (isActive) "Cancelar" else "Reactivar")
                    }
                    IconButton(onClick = { onDelete(booking) }) {
                        Icon(
                            imageVector = Icons.Default.Delete,
                            contentDescription = "Eliminar reserva",
                            tint = Color(0xFFEF5350)
                        )
                    }
                }
            }
        }
    }
}

@Composable
fun BookingsHistoryScreen(
    bookings: List<BookingEntity>,
    onToggleStatus: (BookingEntity) -> Unit,
    onDeleteBooking: (BookingEntity) -> Unit,
    onBack: () -> Unit
) {
    var selectedFilter by remember { mutableStateOf("Todas") }
    val filters = listOf("Todas", "Activa", "Cancelada")

    val filteredBookings = remember(bookings, selectedFilter) {
        if (selectedFilter == "Todas") bookings
        else bookings.filter { it.status == selectedFilter }
    }

    Column(modifier = Modifier.fillMaxSize()) {
        HeaderBanner(
            title = "Historial de Reservas",
            subtitle = "Tus reservas guardadas en Room"
        )

        Column(modifier = Modifier.padding(16.dp)) {
            Button(onClick = onBack, modifier = Modifier.fillMaxWidth()) {
                Text("Volver a la cartelera")
            }

            Spacer(modifier = Modifier.height(10.dp))

            Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                filters.forEach { filter ->
                    FilterChip(
                        selected = selectedFilter == filter,
                        onClick = { selectedFilter = filter },
                        label = { Text(filter) }
                    )
                }
            }

            Spacer(modifier = Modifier.height(10.dp))

            if (filteredBookings.isEmpty()) {
                EmptyView("No hay reservas registradas en esta categoría.")
            } else {
                LazyColumn {
                    items(filteredBookings, key = { it.id }) { booking ->
                        BookingCard(
                            booking = booking,
                            onToggleStatus = onToggleStatus,
                            onDelete = onDeleteBooking
                        )
                    }
                }
            }
        }
    }
}

@Composable
fun StatsScreen(
    stats: CinemaStats,
    onBack: () -> Unit
) {
    val formattedRevenue = String.format(Locale.US, "%.2f", stats.totalRevenue)

    Column(modifier = Modifier.fillMaxSize()) {
        HeaderBanner(
            title = "Estadísticas del Cine",
            subtitle = "Resumen de tus reservas"
        )

        Column(
            modifier = Modifier.padding(16.dp),
            verticalArrangement = Arrangement.spacedBy(12.dp)
        ) {
            StatItemCard(title = "Gasto Total (Reservas Activas)", value = "\$$formattedRevenue", highlight = true)
            StatItemCard(title = "Boletos Activos", value = "${stats.totalTicketsSold} boletos")
            StatItemCard(title = "Películas en Cartelera", value = "${stats.totalMovies} títulos")
            StatItemCard(
                title = "Reservas Activas vs Canceladas",
                value = "${stats.activeBookings} activas / ${stats.canceledBookings} canceladas"
            )

            Spacer(modifier = Modifier.height(12.dp))

            Button(onClick = onBack, modifier = Modifier.fillMaxWidth()) {
                Text("Volver a la cartelera")
            }
        }
    }
}

@Composable
private fun StatItemCard(title: String, value: String, highlight: Boolean = false) {
    Card(
        modifier = Modifier.fillMaxWidth(),
        colors = CardDefaults.cardColors(containerColor = MaterialTheme.colorScheme.surface)
    ) {
        Column(modifier = Modifier.padding(16.dp)) {
            Text(text = title, style = MaterialTheme.typography.bodyMedium)
            Spacer(modifier = Modifier.height(4.dp))
            Text(
                text = value,
                style = MaterialTheme.typography.titleLarge,
                fontWeight = FontWeight.Bold,
                color = if (highlight) MaterialTheme.colorScheme.primary else MaterialTheme.colorScheme.onSurface
            )
        }
    }
}

// ============================================================================
// ARCHIVO ORIGINAL: MainActivity.kt
// ============================================================================

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val database = CineDatabase.getDatabase(applicationContext)
        val repository = CineRepository(
            movieDao = database.movieDao(),
            bookingDao = database.bookingDao(),
            userDao = database.userDao(),
            favoriteDao = database.favoriteDao(),
            movieApi = Network.movieApi,
            tmdbApi = Network.tmdbApi
        )
        val viewModelFactory = CineViewModelFactory(repository, SessionStore(applicationContext))

        setContent {
            CineVerseTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    val viewModel: CineViewModel = viewModel(factory = viewModelFactory)
                    CineApp(viewModel = viewModel)
                }
            }
        }
    }
}

@Composable
fun CineApp(viewModel: CineViewModel) {
    val user by viewModel.currentUser.collectAsStateWithLifecycle()
    val sessionReady by viewModel.sessionReady.collectAsStateWithLifecycle()
    val isSubmitting by viewModel.isSubmitting.collectAsStateWithLifecycle()
    val loginError by viewModel.loginError.collectAsStateWithLifecycle()

    val snackbarHostState = remember { SnackbarHostState() }
    LaunchedEffect(Unit) {
        viewModel.messages.collect { snackbarHostState.showSnackbar(it) }
    }

    Scaffold(snackbarHost = { SnackbarHost(snackbarHostState) }) { innerPadding ->
        Box(modifier = Modifier.padding(innerPadding)) {
            val activeUser = user
            when {
                !sessionReady -> LoadingView("Iniciando...")
                activeUser == null -> LoginScreen(
                    isSubmitting = isSubmitting,
                    errorMessage = loginError,
                    onLogin = { u, p -> viewModel.login(u, p) },
                    onTyping = { viewModel.clearLoginError() }
                )
                // key(user.id): al cambiar de usuario se reconstruye toda la navegación
                else -> androidx.compose.runtime.key(activeUser.id) {
                    MainNavHost(viewModel = viewModel, user = activeUser)
                }
            }
        }
    }
}

@Composable
private fun MainNavHost(viewModel: CineViewModel, user: UserEntity) {
    val navController = rememberNavController()

    val movies by viewModel.movies.collectAsStateWithLifecycle()
    val moviesState by viewModel.moviesState.collectAsStateWithLifecycle()
    val bookings by viewModel.bookings.collectAsStateWithLifecycle()
    val favoriteIds by viewModel.favoriteIds.collectAsStateWithLifecycle()
    val stats by viewModel.stats.collectAsStateWithLifecycle()
    val isSubmitting by viewModel.isSubmitting.collectAsStateWithLifecycle()
    val recommendation by viewModel.recommendation.collectAsStateWithLifecycle()
    val tmdbState by viewModel.tmdbState.collectAsStateWithLifecycle()

    NavHost(navController = navController, startDestination = "home") {

        composable("home") { backStackEntry ->
            HomeScreen(
                userName = user.displayName,
                moviesState = moviesState,
                favoriteIds = favoriteIds,
                isSubmitting = isSubmitting,
                recommendation = recommendation,
                onMovieSelect = { movie -> navController.navigate("booking/${movie.id}") },
                onFavoriteToggle = { viewModel.toggleFavorite(it) },
                onAddMovieClick = { navController.navigate("movie_form/-1") },
                onEditMovieClick = { movie -> navController.navigate("movie_form/${movie.id}") },
                onDeleteMovie = { viewModel.deleteMovie(it) },
                onRetry = { viewModel.refreshMovies() },
                onRefresh = { viewModel.refreshMovies() },
                onSeedSample = { viewModel.seedSampleMovies() },
                onNavigateToFavorites = { navController.navigate("favorites") },
                onNavigateToBookings = { navController.navigate("bookings") },
                onNavigateToStats = { navController.navigate("stats") },
                onLogout = { viewModel.logout() },
                onShake = { candidates -> viewModel.recommendFrom(candidates) },
                onDismissRecommendation = { viewModel.dismissRecommendation() },
                onBookRecommendation = { movie ->
                    viewModel.dismissRecommendation()
                    navController.navigate("booking/${movie.id}")
                }
            )
        }

        composable(
            route = "movie_form/{movieId}",
            arguments = listOf(navArgument("movieId") { type = NavType.IntType })
        ) { backStackEntry ->
            val movieId = backStackEntry.arguments?.getInt("movieId") ?: -1
            val existingMovie = movies.firstOrNull { it.id == movieId }

            MovieFormScreen(
                existingMovie = existingMovie,
                isSubmitting = isSubmitting,
                onSaveNew = { title, genre, rating, duration, synopsis, price, showtimes, photoPath ->
                    viewModel.addMovie(
                        title, genre, rating, duration, synopsis, price, showtimes, photoPath
                    ) { navController.popBackStack() }
                },
                onUpdateExisting = { updated ->
                    viewModel.updateMovie(updated) { navController.popBackStack() }
                },
                onCancel = { navController.popBackStack() }
            )
        }

        composable(
            route = "booking/{movieId}",
            arguments = listOf(navArgument("movieId") { type = NavType.IntType })
        ) { backStackEntry ->
            val movieId = backStackEntry.arguments?.getInt("movieId") ?: -1
            val selectedMovie = movies.firstOrNull { it.id == movieId }

            selectedMovie?.let { movie ->
                BookingScreen(
                    movie = movie,
                    defaultCustomerName = user.displayName,
                    tmdbState = tmdbState,
                    isSubmitting = isSubmitting,
                    onLoadTmdb = { viewModel.loadTmdb(it) },
                    onConfirmBooking = { targetMovie, customer, time, count, vip, total ->
                        viewModel.createBooking(targetMovie, customer, time, count, vip, total) {
                            navController.navigate("bookings") { popUpTo("home") }
                        }
                    },
                    onBack = { navController.popBackStack() }
                )
            }
        }

        composable("bookings") { backStackEntry ->
            BookingsHistoryScreen(
                bookings = bookings,
                onToggleStatus = { viewModel.toggleBookingStatus(it) },
                onDeleteBooking = { viewModel.deleteBooking(it) },
                onBack = { navController.popBackStack() }
            )
        }

        composable("favorites") { backStackEntry ->
            FavoritesScreen(
                favoriteMovies = movies.filter { it.id in favoriteIds },
                onMovieSelect = { movie -> navController.navigate("booking/${movie.id}") },
                onFavoriteToggle = { viewModel.toggleFavorite(it) },
                onBack = { navController.popBackStack() }
            )
        }

        composable("stats") { backStackEntry ->
            StatsScreen(
                stats = stats,
                onBack = { navController.popBackStack() }
            )
        }
    }
}



