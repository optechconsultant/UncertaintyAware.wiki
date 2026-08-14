Out-Of-Domain Detector:
		From Module 1 I will be getting the Centroid and the OOD Threshold
		For the query and that I receive I need to find the distance between the centroid and the query if it is greater then the OOD Threshold I need to  return as OUT OF DOMAIN
	How to Find the distance :
1.	Convert the query to chunks 
2.	Convert the chunks into embeddings 
3.	Calculate the dot product between the centroid and the query 
4.	Calculate the magnitude of the query
5.	Calculate the magnitude of the centroid
6.	Calculate the cosine similarity
7.	Cosine distance=1-cosine similarity
		Now if the distance < OOD Threshold then I need to return OutOfDomain
 
