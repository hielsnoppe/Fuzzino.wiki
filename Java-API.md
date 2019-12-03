# Fuzzino Java API

Example usage:

	public static IntegerGenerator boundaryNumbers (Long lowerBound, Long upperBound) {
		
		IntegerSpecification spec = RequestFactory.INSTANCE.createNumberSpecification();
		spec.setMin(lowerBound);
		spec.setMax(upperBound);
		
		return new BoundaryNumbersGenerator(spec, 0);
	}
	
	for (FuzzedValue<Long> fuzzedValue : boundaryNumbers(0l, 10l)) {
		System.out.println(fuzzedValue);
	}

For more examples see [doc/examples/Java](https://github.com/fraunhoferfokus/Fuzzino/tree/master/doc/examples/Java).

## List of Generators

For a complete list see [doc/Fuzzino_XML_Description.pdf](https://github.com/fraunhoferfokus/Fuzzino/tree/master/doc/Fuzzino_XML_Description.pdf)

* [String Generators](String-Generators)
* Number Generators