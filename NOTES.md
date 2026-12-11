# Seminar 16 — Dependency Injection with Hilt
Mushtariybegim A’zamova

These are proposed solutions and predicted results. Android Studio experiments, screenshots, exact errors and Git commits have not been performed.

## Q1 — Constructor injection
```kotlin
interface Engine { fun start(): Boolean }
class PetrolEngine : Engine { override fun start() = true }
class HardCar { private val engine = PetrolEngine(); fun start() = engine.start() }
class Car(private val engine: Engine) { fun start() = engine.start() }
class FakeEngine : Engine { override fun start() = false }
// JUnit tests
@Test fun hardCarStarts() { assertTrue(HardCar().start()) }
@Test fun brokenEngine() { assertFalse(Car(FakeEngine()).start()) }
```
HardCar cannot accept a broken engine without changing its implementation. Car accepts a fake and its failure behavior can be tested directly.

## Q2 — Classification
(a) Construct: builds its own database. (b) Grab: accesses a global service. (c) Supplied: constructor parameter. (d) Grab: reads composition context. (e) Supplied: factory creates and supplies the ViewModel through the delegate. (f) Supplied: field injection.

## Q3 — Manual container
```kotlin
class AppContainer(context: Context) {
    val client = OkHttpClient.Builder().build().also { println("created client") }
    val retrofit = Retrofit.Builder().baseUrl("https://api.github.com/")
        .client(client).addConverterFactory(GsonConverterFactory.create()).build().also { println("created retrofit") }
    val db = Room.databaseBuilder(context, AppDatabase::class.java, "notes.db").build()
    val dao = db.noteDao().also { println("created DAO") }
    val repository = RoomNoteRepository(dao, Dispatchers.IO).also { println("created repository") }
}
class ManualApp : Application() {
    val container by lazy { AppContainer(this) }
}
```
Prediction: each object is created once per application container, even across three screens. Actual counts pending.

## Q4 — Manual migration
Create branch `git switch -c manual-di`. Move global service/database access to AppContainer. Pass repository to ViewModel factories and obtain the container from ManualApp. Use `git diff --stat` and `git diff --numstat` to count changes. Original Lecture 21 project was not supplied; counts pending.

## Q5 — Dependency graph
Screen -> ViewModel -> Repository -> DAO -> Room -> Context.
Repository -> API -> Retrofit -> OkHttpClient.
Hilt generates factories, manages component lifetimes and validates the graph. Choosing scopes and configuring external dependencies still require developer decisions.

## Q6 — Gradle
```toml
[versions]
hilt = "2.57.1"
[libraries]
hilt-android = { module = "com.google.dagger:hilt-android", version.ref = "hilt" }
hilt-compiler = { module = "com.google.dagger:hilt-android-compiler", version.ref = "hilt" }
[plugins]
hilt = { id = "com.google.dagger.hilt.android", version.ref = "hilt" }
```
Root: `alias(libs.plugins.hilt) apply false`. App: apply Hilt and Kotlin-compatible KSP plugin; add `implementation(libs.hilt.android)` and `ksp(libs.hilt.compiler)`. Missing compiler prevents generation; missing plugin prevents normal Hilt transformation. Exact build output pending.

## Q7 — Application
```kotlin
@HiltAndroidApp
class App : Application()
```
Manifest: `<application android:name=".App" ...>`. Hilt_App is a generated base class managing application injection. Missing registration causes an invalid application at runtime; removing annotation breaks the Hilt root. Exact errors pending.

## Q8 — Field injection
```kotlin
class SimpleLogger @Inject constructor() { fun log() = println("Hello") }
@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    @Inject lateinit var logger: SimpleLogger
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState); logger.log()
    }
}
```
Private injected fields are rejected. Without entry point, accessing logger may throw UninitializedPropertyAccessException. Android creates activities; ordinary classes can receive dependencies through constructors.

## Q9 — Chain
```kotlin
class C @Inject constructor() { init { println("C") } }
class B @Inject constructor(val c: C) { init { println("B") } }
class A @Inject constructor(val b: B) { init { println("A") } }
```
Inject two A fields. Predicted order C, B, A for each; identity comparison is false because A is unscoped.

## Q10 — Dagger errors
Read the missing type at the beginning, follow dependency requests down to the entry point. Missing interface bindings need @Binds; external classes need @Provides. A cycle needs redesign to remove circular dependencies.

## Q11 — Binding
```kotlin
interface Logger { fun log(message: String) }
class LogcatLogger @Inject constructor() : Logger { override fun log(message: String) { android.util.Log.d("Notes", message) } }
class FileLogger @Inject constructor(@ApplicationContext val context: Context) : Logger {
    override fun log(message: String) { context.filesDir.resolve("log.txt").appendText(message + "\n") }
}
@Module @InstallIn(SingletonComponent::class)
abstract class LoggingModule {
    @Binds abstract fun bindLogger(impl: LogcatLogger): Logger
}
```
Change parameter to FileLogger to switch consumers. Runtime verification pending.

## Q12–15 — Modules and qualifiers
```kotlin
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class ApiClient
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class DownloadClient
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class BaseUrl
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class IoDispatcher
@Module @InstallIn(SingletonComponent::class)
object ConfigModule {
    @Provides @BaseUrl fun url(): String = "https://api.github.com/"
    @Provides @IoDispatcher fun io(): CoroutineDispatcher = Dispatchers.IO
}
@Module @InstallIn(SingletonComponent::class)
object NetworkModule {
    @Provides @Singleton @ApiClient fun apiClient() = OkHttpClient.Builder().callTimeout(10, TimeUnit.SECONDS).build()
    @Provides @Singleton @DownloadClient fun downloadClient() = OkHttpClient.Builder().callTimeout(60, TimeUnit.SECONDS).build()
    @Provides @Singleton fun retrofit(@ApiClient client: OkHttpClient, @BaseUrl url: String): Retrofit {
        println("created Retrofit")
        return Retrofit.Builder().baseUrl(url).client(client).addConverterFactory(GsonConverterFactory.create()).build()
    }
    @Provides @Singleton fun service(retrofit: Retrofit): GitHubService = retrofit.create(GitHubService::class.java)
}
@Module @InstallIn(SingletonComponent::class)
object DatabaseModule {
    @Provides @Singleton fun database(@ApplicationContext context: Context): AppDatabase = Room.databaseBuilder(context, AppDatabase::class.java, "notes.db").build()
    @Provides fun noteDao(db: AppDatabase): NoteDao = db.noteDao()
}
class ApiConsumer @Inject constructor(@ApiClient val client: OkHttpClient)
class DownloadConsumer @Inject constructor(@DownloadClient val client: OkHttpClient)
```
Q12: Retrofit should be created once; replace ApiInstance with constructor injection. Q13: unqualified Context has no default binding; application and activity contexts have different lifetimes. Q14: first use @Named("api") and @Named("download") in place of custom annotations at providers and consumers. Custom qualifiers avoid string typos and improve refactoring. Removing a qualifier causes a missing binding. Q15: inject dispatcher into repository and use withContext; test with StandardTestDispatcher(testScheduler). Actual errors pending.

## Q16 — Scope predictions
| Scope | Activity 1 | Activity 2 | VM in Activity 1 | Activity 1 rotated |
|---|---|---|---|---|
| None | U1 | U2 | U3 | U4 |
| Singleton | S1 | S1 | S1 | S1 |
| ActivityRetainedScoped | R1 | R2 | R1 | R1 |
| ViewModelScoped | illegal | illegal | V1 | V1 if same VM |
```kotlin
class Unscoped @Inject constructor() { init { println("unscoped") } }
@Singleton class Shared @Inject constructor() { init { println("singleton") } }
@ActivityRetainedScoped class Retained @Inject constructor() { init { println("retained") } }
@ViewModelScoped class VmOnly @Inject constructor() { init { println("viewmodel") } }
```
ViewModelScoped cannot be directly injected into activities. Actual observations pending.

## Q17 — Hierarchy
SingletonComponent -> ActivityRetainedComponent -> ActivityComponent -> FragmentComponent.
ActivityRetainedComponent -> ViewModelComponent (separate child).
Singleton needing ActivityScoped: illegal. ActivityScoped needing Singleton: legal. ViewModelScoped in activity: illegal. Singleton, retained component and retained ViewModel survive rotation; ActivityComponent does not.

## Q18 — Illegal dependencies
```kotlin
@ActivityScoped class ActivityObject @Inject constructor()
@Singleton class BadSingleton @Inject constructor(val dependency: ActivityObject)
@Singleton class BadContext @Inject constructor(@ActivityContext val context: Context)
```
Request these from a singleton entry point to trigger errors. These bindings would retain a short-lived activity beyond its lifetime. Exact errors pending.

## Q19 — Multi-module
Use :app -> :feature-notes and :data; :feature-notes -> :data. DatabaseModule belongs in data, ViewModel and screen in feature-notes, App in app. Removing direct data dependency may still work if data remains visible transitively; otherwise compilation or Hilt graph generation fails. Actual result pending.

## Q20 — Scope choices
UserSession: Singleton with thread-safe mutable state. NoteListState: ViewModelScoped for one navigation entry. HttpClient: Singleton because expensive and designed for sharing. DateFormatter: unscoped if cheap; avoid sharing mutable unsafe formatters. AuthToken: inject a session/token provider that updates on login, not a permanently cached token. Singleton is wrong for screen-specific state or short-lived context.

## Q21 — Migration
Create hilt branch from original app. Add App, modules and @AndroidEntryPoint. Replace factories with @HiltViewModel and hiltViewModel(). Remove AppContainer and global providers. Compare branches with git diff --numstat manual-di hilt. Counts pending.

## Q22–23 — Repository and ViewModels
```kotlin
interface NoteRepository { suspend fun all(): List<Note>; suspend fun add(note: Note) }
class RoomNoteRepository @Inject constructor(private val dao: NoteDao, @IoDispatcher private val io: CoroutineDispatcher) : NoteRepository {
    override suspend fun all() = withContext(io) { dao.all() }
    override suspend fun add(note: Note) = withContext(io) { dao.insert(note) }
}
class FakeNoteRepository @Inject constructor() : NoteRepository {
    private val notes = mutableListOf<Note>()
    override suspend fun all() = notes.toList()
    override suspend fun add(note: Note) { notes.add(note) }
}
@Module @InstallIn(SingletonComponent::class)
abstract class RepositoryModule { @Binds @Singleton abstract fun repo(impl: RoomNoteRepository): NoteRepository }
@HiltViewModel class NoteDetailViewModel @Inject constructor(handle: SavedStateHandle, val repository: NoteRepository) : ViewModel() {
    val noteId = requireNotNull(handle.get<Long>("noteId"))
}
@HiltViewModel class NoteListViewModel @Inject constructor(val repository: NoteRepository) : ViewModel() {
    suspend fun notes() = repository.all()
}
```
Use route note/{noteId} with NavType.LongType. Don't keep activities tests activity recreation, not necessarily process death. For debug fake mode use mutually exclusive source-set modules with @Binds to FakeNoteRepository in debug and RoomNoteRepository in release. Screenshots pending.

## Q24 — Receiver
```kotlin
abstract class BaseReceiver : BroadcastReceiver() { override fun onReceive(context: Context, intent: Intent) {} }
@AndroidEntryPoint class BootReceiver : BaseReceiver() {
    @Inject lateinit var logger: Logger
    override fun onReceive(context: Context, intent: Intent) {
        super.onReceive(context, intent)
        logger.log("Received ${intent.action}")
    }
}
```
Injection happens in the generated receiver onReceive because Android constructs the receiver. Removing super can bypass injection. Actual log pending.

## Q25 — Shared draft
```kotlin
@HiltViewModel class DraftViewModel @Inject constructor() : ViewModel() {
    var title by mutableStateOf("")
    var body by mutableStateOf("")
    override fun onCleared() { println("Draft cleared"); super.onCleared() }
}
// Inside NavHost:
navigation(startDestination = "title", route = "edit") {
    composable("title") { entry ->
        val parent = remember(entry) { navController.getBackStackEntry("edit") }
        val vm: DraftViewModel = hiltViewModel(parent)
        Column { TextField(vm.title, { vm.title = it }); Button({ navController.navigate("body") }) { Text("Next") } }
    }
    composable("body") { entry ->
        val parent = remember(entry) { navController.getBackStackEntry("edit") }
        val vm: DraftViewModel = hiltViewModel(parent)
        Column { Text(vm.title); TextField(vm.body, { vm.body = it }) }
    }
}
```
Both screens should share the draft until the graph is popped. Runtime verification pending.

## Q26 — Testing
@TestInstallIn replaces a production module in test components. @HiltAndroidTest generates test components, HiltAndroidRule manages them and injects fields, and the runner uses HiltTestApplication. Constructor-based unit tests can pass fakes directly.

## Q27 — JVM tests
```kotlin
@Test fun fakeInitiallyEmpty() = runTest { assertTrue(FakeNoteRepository().all().isEmpty()) }
@Test fun fakeAddsNote() = runTest {
    val repo = FakeNoteRepository(); val note = Note(1, "Study")
    repo.add(note); assertEquals(listOf(note), repo.all())
}
@Test fun listViewModel() = runTest { assertTrue(NoteListViewModel(FakeNoteRepository()).notes().isEmpty()) }
@Test fun detailArgument() { assertEquals(7L, NoteDetailViewModel(SavedStateHandle(mapOf("noteId" to 7L)), FakeNoteRepository()).noteId) }
```
Repository and ViewModels can be constructed without Hilt. For RoomNoteRepository use a fake DAO and StandardTestDispatcher(testScheduler). Run ./gradlew test; timing pending.

## Q28 — Instrumentation
```kotlin
class HiltTestRunner : AndroidJUnitRunner() {
    override fun newApplication(cl: ClassLoader?, name: String?, context: Context?): Application =
        super.newApplication(cl, HiltTestApplication::class.java.name, context)
}
@HiltAndroidTest class InjectionTest {
    @get:Rule val hiltRule = HiltAndroidRule(this)
    @Inject lateinit var repository: NoteRepository
    @Test fun injectRepository() { hiltRule.inject(); assertNotNull(repository) }
}
```
Register runner in defaultConfig; add androidTestImplementation hilt-android-testing and kspAndroidTest hilt-android-compiler, version 2.57.1. Without runner the test application is wrong; without rule component setup fails; without inject field remains uninitialized. Exact failures pending.

## Q29 — In-memory database
```kotlin
@Module @TestInstallIn(components = [SingletonComponent::class], replaces = [DatabaseModule::class])
object TestDatabaseModule {
    @Provides @Singleton fun db(@ApplicationContext context: Context): AppDatabase = Room.inMemoryDatabaseBuilder(context, AppDatabase::class.java).build()
    @Provides fun dao(db: AppDatabase): NoteDao = db.noteDao()
}
// Compose test body (requires a Hilt Compose test host and matching UI)
composeRule.onNodeWithText("Study").assertDoesNotExist()
composeRule.onNodeWithTag("noteInput").performTextInput("Study")
composeRule.onNodeWithText("Add").performClick()
composeRule.onNodeWithText("Study").assertExists()
```
Run twice with fresh test components; expected empty initial state. Actual runs pending.

## Q30 — Capstone plan
GitHub users screen -> UserViewModel -> UserRepository -> GitHubService and Room user cache. Notes screen -> NoteListViewModel -> NoteRepository -> NoteDao. Use modules and qualifiers above; add user entity, DAO, repository, UI and MockWebServer replacement module. Ten proposed tests: hard car, broken engine, empty fake, add note, list VM, detail argument, dispatcher, injected repository, add note UI, cached users after network failure. This is a partial solution, not a complete runnable capstone. Build, test results, screenshots and one commit per question remain to be completed.

Reference: https://developer.android.com/training/dependency-injection/hilt-android
