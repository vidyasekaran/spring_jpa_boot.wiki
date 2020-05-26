Welcome to the spring_jpa_boot wiki!


For license4j generator api below were the mappings used for domains

Customer  ( 1 customer is mapped to many licenses)

@Id
@GeneratedValue(generator= “UUID”)
@GenericGenerator(name=“UUID”, strategy=“org.hibernate.id.UUIDGenerator”)
@column(name=“CUSTOMER_ID”,updatable=false,nullable=false)
Private UUID customerId;

@OneToMany(mappedBy = “customer”)
Private List<license> licenses;

———————————-

License

@manytoone(fetch= FetchType.LAZY,cascade= CascadeType.MERGE)
@Joincolumn(name=“customer_id”)
Private Customer customer;


@manyTomany(fetch= FetchType.LAZY,cascade= CascadeType.MERGE)
@JoinTable(name=“LICENSE_FEATURE”’joinColumns=@JoinColumn(name=“LICENSE_ID”), inverseJoinColumns=@JoinColumn(name=“FEATURE_ID”))
Private Set<feature> mappedFeature = new HashSet<feature>();

———————————-
feature

@manyTomany(mappedBy = “mappedfeatures”,cascade =CascadeType.MERGE)
Private Set<license> mappedLicense = new HashSet<License>();


@manytoone(fetch= FetchType.LAZY,cascade= CascadeType.MERGE)
@Joincolumn(name=“customer_id”)
Private Product product;

—————————————-

Product

@OneToMany(mappedBy = “product”)
Private Set<feature> Feature = new HashSet<Feature>();

—————————-
RESTful API Example with Spring Boot, Spring Data REST and MySQL

https://hellokoding.com/restful-api-example-with-spring-boot-spring-data-rest-and-mysql/
#https://spring.io/guides/gs/accessing-data-mysql/


