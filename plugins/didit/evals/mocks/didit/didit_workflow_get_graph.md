{
  "workflow_id": "wf-0001-kyc",
  "workflow_label": "KYC standard",
  "status": "published",
  "version": 3,
  "is_editable": false,
  "start_node": "ocr_1",
  "nodes": {
    "ocr_1": {
      "feature": "OCR",
      "next": "liveness_1",
      "node_type": "feature"
    },
    "liveness_1": {
      "feature": "LIVENESS",
      "next": "face_match_1",
      "node_type": "feature"
    },
    "face_match_1": {
      "feature": "FACE_MATCH",
      "next": "status_1",
      "node_type": "feature"
    },
    "status_1": {
      "status": "Determine",
      "node_type": "status"
    }
  },
  "returned_data": [
    "full_name",
    "date_of_birth",
    "document_number",
    "nationality"
  ],
  "age_assurance": {
    "checks_age": false
  }
}
