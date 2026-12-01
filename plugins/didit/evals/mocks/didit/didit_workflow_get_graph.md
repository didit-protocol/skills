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
      "next": "liveness_1"
    },
    "liveness_1": {
      "feature": "LIVENESS",
      "next": "face_match_1"
    },
    "face_match_1": {
      "feature": "FACE_MATCH",
      "next": "status_1"
    },
    "status_1": {
      "type": "status",
      "status": "Determine"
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
